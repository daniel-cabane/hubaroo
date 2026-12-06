# Rework: Remove the parcours page

Status: **ready to implement**. Product decisions in section 3 are confirmed.

---

## Spec review

### Strengths & Core Takeaways

The objective is a deletion: one screen repeats the class page, so it should go away, its route should go away, and every link that opened it should open the class instead. Unused components that exist only for that screen should go with it.

### Ambiguities & Open Questions

Resolved and confirmed in section 3. The original note says "jump page", which is not a route name in this app.

- The screen that repeats the class page is the parcours page, `course-details-view.vue`, at `/my/divisions/:id/courses/:courseId` (`CourseDetails`). Feature 20 copied that screen into the Parcours tab of `division-details-view.vue`. The live jump (`JumpAttempt`) and the correction (`JumpResults`) are not that screen. Students still need both, and the class page does not replace them.
- Archiver, Activer, and Supprimer for a parcours exist only on the page being deleted. The class page shows "(Archivé)" in the course select and has no control that sets it. Deleting the page without moving those buttons removes the only UI for `updateCourse` and `deleteCourse`.
- A class can hold several parcours. The Parcours tab otherwise selects the course with the latest jump, then replaces that with a course that has an `active` or `expiring` jump. Sending the teacher to the class with no course id can open the wrong parcours.
- The pocket is the only UI that still navigates to `CourseDetails`. Those links are course-level. Clicking "Saut 3" opens the whole parcours table, not a scrolled column and not one attempt.

### Additions & Suggestions

- Keep a redirect on the old path. `routes/web.php` serves the SPA for every unknown URL, and the Vue router has no not-found page. A bookmark to `/my/divisions/5/courses/12` would otherwise render a blank main area.
- Apply `?tab` and `?course` once, when the class page mounts, then `router.replace` to `/my/divisions/:id` with no query. The pocket lives only on the home page, so a pocket click always mounts the class page. Do not watch the query after that.
- Coerce `course` with `Number` and match `course.id` from the list just fetched for this class. A missing or foreign id is ignored and the existing default selection runs.
- A pinned course wins over both defaults: latest jump, and the active-jump tab focus. Assign `selectedCourseId` once so the existing `watch` fetches details a single time.
- Move the three parcours actions onto the Parcours tab, using the same visibility rules and the same French confirm copy. Reload details after archive or unarchive so the button flips. After a successful delete, clear the selection and run the normal default (or show "Aucun parcours" when the list is empty). On failure, leave the confirm open and show `courseStore.error`. The class page does not render that error today, so a silent close looks like a no-op.
- Students who open the old URL land on the class page and ignore `tab` and `course`. The details endpoint already forbids students (`CourseTest`: "student cannot access course details endpoint"). The student class page has no Parcours tab.

### Recommended Deletions / Simplifications

- Do not delete `JumpQuestionBreakdown.vue` or `SuggestedQuestionOverlay.vue`. The class page imports both. The parcours page has no child component of its own.
- Do not delete `courseStore`, `GET /api/courses/{course}/details`, or the archive and delete endpoints. The class page still loads details, and the moved buttons still call `updateCourse` and `deleteCourse`.
- Do not delete `jump-attempt-view.vue`, `jump-results-view.vue`, or their routes. Do not retarget student pocket links, `RecentAttemptsPanel`, `AlertCenter`, or the in-jump handoff from attempt to results.
- Do not extract the duplicated observation code, split `division-details-view.vue`, or hunt for other dead files. The bundle win is dropping the static import of `course-details-view.vue`.
- Do not edit older feature notes (20, 22, 25, 26, 27). This file supersedes the teacher pocket routes in feature 26 that still name `CourseDetails`.
- Do not add a test runner. `package.json` has no Vue test script. PHP tests already cover course archive, delete, and details. This change does not alter the API.

---

## Implementation plan

### 1. Objective

Remove the standalone parcours page and send every remaining entry point to the class page, on the Parcours tab, with the same parcours selected.

Keep jump taking and jump correction. Keep archive, reactivate, and delete for a parcours by placing those actions on the Parcours tab.

### 2. Why this change is needed

`division-details-view.vue` already renders the parcours table, jump menu, observation modal, new-jump modal, and suggested-questions modal. `course-details-view.vue` is an older copy of that UI, still imported by `resources/js/router.js` and still opened from the teacher pocket in `resources/js/components/pocket/PocketPanel.vue` (`jumpRoute`, `openRecap`, `openFresh`).

Two behaviors exist only on the old page:

- Archiver, when the parcours is not archived and it has at least one jump. Confirm title: "Archiver ce parcours ?". Body: "Le parcours ne sera plus accessible aux élèves. Vous pourrez le réactiver à tout moment."
- Activer, when the parcours is archived.
- Supprimer, when the parcours has no jumps. This is a separate `v-if`, not an `else`, so an archived parcours with no jumps shows both Activer and Supprimer. Confirm title: "Supprimer ce parcours ?". Body: "Cette action est irréversible. Un parcours avec des sauts ne peut pas être supprimé."

The API rejects deleting a parcours that still has jumps with 422. The button stays hidden in that case. `tests/Feature/CourseTest.php` already covers archive, delete, and the 422.

### 3. Product decisions

| # | Decision | Locked answer |
| --- | --- | --- |
| 1 | Which page is removed | **`course-details-view.vue` and the `CourseDetails` route.** `JumpAttempt` (`/parcours/jump/:jumpId/attempt/:attemptId?`) and `JumpResults` (`/parcours/jump/:jumpId/results/:attemptId`) stay. |
| 2 | Archive, reactivate, delete parcours | **Move them onto the Parcours tab** of the class page, same rules and same copy as section 2. Do not drop the actions. |
| 3 | Where a teacher link lands | **Class page, Parcours tab, that parcours selected.** Query: `tab=parcours` and `course={courseId}`. The pinned course wins over latest-jump and over active-jump autofocus. |
| 4 | Clicking one jump chip in the pocket | **Open that parcours's table.** Do not scroll to the column and do not open the observation modal. |
| 5 | Old URL | **Redirect** `/my/divisions/:id/courses/:courseId` to the same class URL and query. The redirect has no route name. Remove the name `CourseDetails`. |
| 6 | Student opening that URL | **Class page, student view.** Ignore `tab` and `course`. |
| 7 | Suggested questions in the pocket | **Leave them.** The teacher already opens the question in the pocket (`openQuestion`). Do not route that row to the class page and do not auto-open the suggested-questions modal. |

### 4. Out of scope

- Jump attempt, jump results, rejoin, grading, expiry, and realtime events.
- The student class page, apart from ignoring the new query.
- Home-page "create a jump", which already navigates to `DivisionDetails` with no course id. The class page's existing autofocus still applies there.
- API controllers, form requests, policies, stores, and Pest tests.
- Refactors inside `division-details-view.vue` beyond the query read and the three parcours buttons.
- Editing older files in `features/`.

### 5. Files

| File | Change |
| --- | --- |
| `resources/js/components/views/course-details-view.vue` | Delete. |
| `resources/js/router.js` | Remove the import and the `CourseDetails` record. Add an unnamed redirect on the same path. |
| `resources/js/components/pocket/PocketPanel.vue` | Teacher targets in `jumpRoute`, `openRecap`, and `openFresh` go to `DivisionDetails` with the query in section 3. Student branches stay. |
| `resources/js/components/views/division-details-view.vue` | Read the query once in `onMounted`. Add Archiver, Activer, and Supprimer for the selected parcours. |

No other Vue file navigates to `CourseDetails` or to `/my/divisions/:id/courses/:courseId`. Confirm with a search before finishing. `loadCourseDetails` in the class page is a function name, not the route.

### 6. Router

Replace the current record:

```js
{
    path: "/my/divisions/:id/courses/:courseId",
    name: "CourseDetails",
    component: CourseDetailsView,
    meta: { requiresAuth: true }
}
```

with a redirect and no component import:

```js
{
    path: "/my/divisions/:id/courses/:courseId",
    redirect: (to) => ({
        name: "DivisionDetails",
        params: { id: to.params.id },
        query: { tab: "parcours", course: String(to.params.courseId) },
    }),
    meta: { requiresAuth: true },
}
```

`beforeEach` already sends guests to `/login` when `meta.requiresAuth` is set. Keep that on the redirect so a logged-out bookmark still hits login.

### 7. Pocket links

Teacher branch only, in all three places. `division.id` is the class id. `jump.course_id` or `grade.course_id` is the parcours id.

```js
{
    name: "DivisionDetails",
    params: { id: division.id },
    query: { tab: "parcours", course: String(courseId) },
}
```

Leave these student paths as they are:

- `jumpRoute` returns `JumpAttempt` with `jump.id`.
- `openRecap` and `openFresh` open `JumpAttemptDetailModal`.
- `sessionRoute`, `recentSessionRoute`, and "Voir la classe" stay.

### 8. Class page: open the requested parcours

In `onMounted`, after `courseStore.fetchCourses(divisionId)` and only when `isTeacher`:

1. Read `route.query.course`. A match is `courseStore.courses.find(c => c.id === Number(route.query.course))`.
2. If it matches, set `selectedCourseId` to `match.id` and `switchTab('parcours')`. Skip the latest-jump loop and skip the active-jump / active-session autofocus.
3. If it does not match, keep today's selection: latest jump, then active or expiring jump forces the Parcours tab, otherwise an active session forces the Sessions tab.
4. If there is no pinned course and `route.query.tab` is `eleves`, `sessions`, or `parcours`, `switchTab` to that value. A pinned course always wins, so a pocket link never lands on Élèves.
5. Students ignore both query keys.
6. Then `router.replace({ name: 'DivisionDetails', params: { id: divisionId } })` when the query was present, so a refresh uses the normal default. Replace only the query. Do not push a second history entry.

`watch(selectedCourseId)` already calls `loadCourseDetails`. Do not call it again beside the assignment.

### 9. Class page: parcours archive and delete

Place the buttons in the Parcours tab toolbar, after "Questions suggérées" and before "Nouveau parcours". They act on the selected parcours.

Use `selectedCourseData.course` for `archived` and `selectedCourseData.jumps` for the count, so the buttons match the table just loaded. Hide all three while `selectedCourseData` is null.

| Button | Shown when | Action |
| --- | --- | --- |
| Archiver | not archived and `jumps.length > 0` | Confirm, then `courseStore.updateCourse(id, { archived: true })`, then `loadCourseDetails()`. |
| Activer | archived | No confirm. `courseStore.updateCourse(id, { archived: false })`, then `loadCourseDetails()`. |
| Supprimer | `jumps.length === 0` | Confirm, then `courseStore.deleteCourse(id)`. |

Copy the two confirm modals from `course-details-view.vue` (titles and bodies in section 2). One modal at a time.

After a successful delete:

- The store already drops the parcours from `courses`.
- Set `selectedCourseId` to null and `selectedCourseData` to null.
- If `courses` is not empty, apply the same latest-jump default used on first load and assign that id once.
- Stay on the Parcours tab.

After a failed delete or archive, keep the confirm open and show `courseStore.error` inside it. Do not navigate away. Success closes the confirm.

Archiving does not leave the class page. The select label already reads "(Archivé)" from `course.archived` on the list, which `updateCourse` patches. The reload keeps the details payload on the same flag.

Do not add archive or delete anywhere else. Do not change "Nouveau saut" or "Questions suggérées".

### 10. What must still be true after the delete

Search the repo for `CourseDetails`, `course-details-view`, and `name: "CourseDetails"`. The only remaining hit is the redirect path in `router.js`. `fetchCourseDetails` and `loadCourseDetails` stay.

These routes still resolve to their current components:

- `JumpAttempt`
- `JumpResults`
- `DivisionDetails`

`JumpQuestionBreakdown.vue` and `SuggestedQuestionOverlay.vue` stay on disk and stay imported by the class page.

`npm run build` succeeds. A missing import of the deleted view fails the build, which is the check that the router no longer references it.

No PHP test run is required, because no PHP file changes. Do not add a Pest test for a Vue redirect.

### 11. Browser check

Teacher:

- From the pocket, open an open jump, a "Vient de se terminer" row, and a recent jump chip. Each lands on that class, Parcours tab, that parcours's table. The address bar ends on `/my/divisions/{id}` with no query.
- A class with two parcours and an active jump on the other one still opens the parcours that was clicked.
- Archiver on a parcours that has jumps, then Activer, and the select label gains and loses "(Archivé)".
- Supprimer is absent while a jump exists. On a parcours with no jumps, confirm deletes it and the select moves to another parcours, or to "Aucun parcours" when it was the last one.
- Suggested-questions row in the pocket still opens the pocket overlay.
- Start a jump from the student side of a class only to confirm the teacher path did not remove `JumpAttempt`. Cancel out. Do not need a full attempt.

Student:

- Pocket "Commencer le saut" / "Reprendre le saut" still opens `JumpAttempt`.
- A finished jump chip still opens the jump modal, not the class page.
- Opening `/my/divisions/{id}/courses/{courseId}` while logged in as a student shows the student class page.

Logged out:

- Opening the old parcours URL redirects to `/login`.

Direct URL, teacher:

- `/my/divisions/{id}/courses/{courseId}` opens the Parcours tab on that parcours.
- `/my/divisions/{id}/courses/999999` (unknown id) uses the normal default selection and does not show an error.
