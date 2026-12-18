# Test checklist (do this on the deployed site, with a second private browser window for the public view)
Tick each item. If one fails, send me the exact message you see.

**Login and security**
- [ ] Sign in with your Login ID and password. A wrong password shows "Incorrect login ID or password."
- [ ] Visiting /dashboard while signed out sends you to /login.
- [ ] Change your password (Website settings), sign out, sign in with the new one.
- [ ] View page source on the public site: no passwords or service key appear.
- [ ] Self-registration is off (Supabase step 5).

**Permissions** (create one account per role under Staff Accounts)
- [ ] Administration: sees the dashboard but no Staff Accounts or Audit Log.
- [ ] Supervisor: sees Personnel Roster and Divisions; can edit existing records but not add or delete.
- [ ] Applications: submitting the same name twice within 24 hours is refused; the form still works for a different name.
- [ ] Regular Trooper: "No dashboard access"; can open a members-only document.
- [ ] Signed out: cannot see a staff-only or members-only document.

**Autosave and public updates**
- [ ] Edit an announcement title: Saving... then Saved. Refresh the public homepage in the other window: the change is there.
- [ ] Pin an announcement: it moves to the top.
- [ ] Switch a division OPEN/CLOSED and edit a requirement: the Divisions page updates.
- [ ] Turn your internet off, edit a field: "Save failed. Retry" appears; turn it on, Retry works.
- [ ] Delete something: a confirmation appears first.

**Content**
- [ ] Roster: the spreadsheet tab shows your sheet; import your CSV; the Website roster tab shows the people with working search and division filter.
- [ ] Documents: upload a PDF, set it public, open it in the viewer, download it. Replace the file. Set it staff-only and confirm the signed-out window can't see it.
- [ ] Command staff: add a profile with a photo; use Move up and Move down (order changes on /command and the homepage); check the homepage and /command.
- [ ] Recruitment: set OPEN, submit an application from the public window, review it under Applications. Set CLOSED: the form disappears.
- [ ] Homepage: upload a banner image and edit the welcome text.
- [ ] Audit log lists your edits with your username.

**Devices**
- [ ] Phone-width browser: navigation wraps and is usable, roster table scrolls sideways, forms work.
- [ ] Keyboard only: you can tab to every link and button and see where focus is.
