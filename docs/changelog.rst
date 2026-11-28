.. SPDX-FileCopyrightText: 2026 calendaring-sync contributors
.. SPDX-License-Identifier: AGPL-3.0-or-later

==========
Change log
==========

.. meta::
   :description: Every release of calendaring-sync, newest first, with what changed in each one.

Every calendaring-sync release, newest first: new features, bug fixes, breaking changes, and documentation updates, each linked to its issue when it has one.

.. py:currentmodule:: calendaring_sync

.. Do *NOT* add new change log entries to this file.
   Instead create a file in the news directory.
   See CONTRIBUTING.md for the change log entry format.

.. towncrier release notes start

0.1.0 (2026-11-28)
------------------

New features
~~~~~~~~~~~~

- Added :class:`~calendaring_sync.replica.Replica`, which keeps each scope's sync token and records in a :class:`~calendaring_sync.store.memory.MemoryStore` or :class:`~calendaring_sync.store.sqlite.SQLiteStore` and applies each change set in one transaction. Every change a sync makes goes into a change feed that your application reads from its own cursor. (`#7 <https://github.com/PyCalendar/calendaring-sync/issues/7>`_)
- Added local edits and conflict detection: :class:`~calendaring_sync.replica.Replica` records your changes, deletes and creates, and stores a conflict wherever the server changed an object you also edited. Content is bytes, kept exactly as the server sent it. (`#8 <https://github.com/PyCalendar/calendaring-sync/issues/8>`_)
- Added pushes and conflict resolution: a :class:`~calendaring_sync.session.Session` claims each pending edit before it's sent, so no other process sends it at the same time, and records how the push ended. :meth:`Replica.resolve() <calendaring_sync.replica.Replica.resolve>` resolves one conflict with your edit, the server's copy, a :class:`~calendaring_sync.objects.resolution.Merge` built with the adapter's :meth:`~calendaring_sync.adapters.base.Adapter.edit_fields`, or a delete, and :meth:`Replica.resolve_conflicts() <calendaring_sync.replica.Replica.resolve_conflicts>` resolves every open one with your function and returns which it resolved, left open, or found changed. (`#9 <https://github.com/PyCalendar/calendaring-sync/issues/9>`_)
- Added the CalDAV adapter, :class:`~calendaring_sync.adapters.caldav.CalDAVAdapter` and :class:`~calendaring_sync.adapters.caldav.AsyncCalDAVAdapter`, which syncs one calendar through python-caldav 3.7.0 or later; install it with the ``caldav`` extra. A calendar the server no longer has raises :exc:`~calendaring_sync.error.ScopeGoneError`, and a full listing the server cuts short raises :exc:`~calendaring_sync.error.IncompleteListingError`. (`#10 <https://github.com/PyCalendar/calendaring-sync/issues/10>`_)
- Added the JMAP adapter, :class:`~calendaring_sync.adapters.jmap.JMAPAdapter` and :class:`~calendaring_sync.adapters.jmap.AsyncJMAPAdapter`, which syncs one account's calendar events through calendaring-jmap 2.0.1 or later; install it with the ``jmap`` extra. A create or change the server refuses because another event holds its ``uid`` becomes a conflict, including one Stalwart 1.0 refuses for an instance of that ``uid`` in the same calendar. (`#11 <https://github.com/PyCalendar/calendaring-sync/issues/11>`_)
- Added the adapter base classes :class:`~calendaring_sync.adapters.base.Adapter`, :class:`~calendaring_sync.adapters.base.SyncAdapter` and :class:`~calendaring_sync.adapters.base.AsyncAdapter` in :mod:`calendaring_sync.adapters.base`: an adapter for another protocol writes how it reads changes and sends one edit, and gets the rest of a sync, and an asynchronous variant, from them. (`#12 <https://github.com/PyCalendar/calendaring-sync/issues/12>`_)
- In :class:`~calendaring_sync.store.memory.MemoryStore` and :class:`~calendaring_sync.store.sqlite.SQLiteStore`, a read in another thread doesn't wait for a write, only for its commit. In SQLite's default journal mode, that commit waits for the reads, and the write holds its changes in memory until then: for a large listing, about as much again as its change set. (`#24 <https://github.com/PyCalendar/calendaring-sync/issues/24>`_)
- The public methods of :class:`~calendaring_sync.replica.Replica`, :class:`~calendaring_sync.session.Session`, the stores and the adapters, and the values an adapter or application builds, check their argument types and raise :exc:`TypeError` for a wrong one; a subclass of ``str`` or ``int``, such as an enum, counts as wrong. (`#27 <https://github.com/PyCalendar/calendaring-sync/issues/27>`_)
- A :class:`~calendaring_sync.store.memory.MemoryStore` takes a :class:`~calendaring_sync.store.memory.MemoryKeeper`, which loads its data when the store opens and saves it each time a write commits, so the data can live in a file or anywhere else. (`#28 <https://github.com/PyCalendar/calendaring-sync/issues/28>`_)
- :attr:`Record.server_containers <calendaring_sync.objects.record.Record.server_containers>` gives the containers of the server's copy of a record, read from the same copy as :attr:`~calendaring_sync.objects.record.Record.server_version`. (`#34 <https://github.com/PyCalendar/calendaring-sync/issues/34>`_)
- A store is a :class:`~calendaring_sync.store.base.StateStore` over a :class:`~calendaring_sync.store.base.Storage`. To keep sync state somewhere new, implement :class:`~calendaring_sync.store.base.Storage` and :class:`~calendaring_sync.store.base.StorageTransaction`; the store adds every check, transaction rule and error. (`#40 <https://github.com/PyCalendar/calendaring-sync/issues/40>`_)
- A push the server won't take as it was sent, such as a write to a calendar you may only read or content the calendar won't store, ends :class:`~calendaring_sync.objects.push.NotAllowed` and becomes a conflict of kind :attr:`~calendaring_sync.objects.conflict.ConflictKind.NOT_ALLOWED`, with the server's explanation in :attr:`Conflict.reason <calendaring_sync.objects.conflict.Conflict.reason>`, instead of stopping every sync; each adapter maps its protocol's refusals to it.


Documentation
~~~~~~~~~~~~~

- Added a design page that walks through one sync with state diagrams, a page on how each adapter maps its protocol onto that design, a glossary of sync terms, and a server compatibility reference. (`#6 <https://github.com/PyCalendar/calendaring-sync/issues/6>`_)
- Added a quickstart, how-to guides for each task from connecting to a server to writing an adapter or using the core without one, pages on when to use calendaring-sync and on what it guarantees, and the risks to know on the security page. Every code example on these pages runs as a test. (`#12 <https://github.com/PyCalendar/calendaring-sync/issues/12>`_)
- Renamed the :program:`sphinx-apidoc` templates in :file:`docs/_templates/apidoc/` from the ``.rst_t`` suffix to ``.rst.jinja``, the names Sphinx looks for first.
- Switched development to uv, with the dependencies in dependency groups instead of the ``dev`` and ``docs`` extras, and to a :file:`Makefile` for the common commands: tests, linting, type checks and the docs build.
- The reference pages under :file:`docs/reference/api/` are now generated from source with :program:`sphinx-apidoc` instead of written by hand.
- Vale now installs with the docs, checks word casing with ``Vale.Terms``, and fails the docs check on an error.
