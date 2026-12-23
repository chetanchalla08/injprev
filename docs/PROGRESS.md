# Progress log

Short dated notes on what changed. Details and numbers are in VALIDATION.md.

## 2026-11-22

- Swings the arm rules leave unlabelled are now labelled from the side the ball was on at contact (PR #2).
- Backhands with a hidden backswing are labelled from the part of the swing seen before the hit (PR #3).
- Still open on p12_rally_front: 4 undetected backhands, 2 false serves, about 9 false swings.
- Tests for the hidden-backswing rules now run from four camera angles, and for left-handers (PR #4).

## 2026-11-23

- New test: no backhand is claimed when the hand stays hidden right up to the hit.
- VALIDATION next steps now list the small-player problems (undetected backhands, false serves, false swings).
- Main reached 30 commits; aiming for a steady count each day.
- Filming tip for better results: the player fills at least a third of the frame height, at 60 fps.
- Next up: the two false serves on p12_rally_front (108.6 s and 119.8 s).

## 2026-11-24

- Fast hand movement that is mostly up and down (ready position, recovery) is no longer a swing (PR #6). Tune false swings 21 -> 15.
- Forehands whose take-back is hidden behind the racket head are labelled forehand with low confidence (PR #6).
- p12_rally_front now has 4 unlabelled swings instead of 7: two false swings (116.2 s, 127.3 s) and two forehands the pose cannot read (88.7 s, 101.2 s).
- Left-handed tests added for both new rules, and the up-and-down test now runs from six camera angles (PR #7 and this batch).
- Next up: a clip of the same player filmed closer, added to held-out, to see how much of the small-player trouble is down to size.

## 2026-11-25

- No pipeline changes today; this entry tracks what is still open.
- p12_rally_front still has two false swings (116.2 s, 127.3 s).
- p12_rally_front still has two forehands the pose cannot read (88.7 s, 101.2 s).
- The four undetected backhands on p12_rally_front are still open.
- The two false serves on p12_rally_front (108.6 s and 119.8 s) are still open.
- Tune false swings stand at 15 after the up-and-down fix (PR #6).
- Filming reminder: the player should fill at least a third of the frame height, at 60 fps.
- Next up: film the same player closer and add the clip to held-out.

## 2026-11-26

- No pipeline changes today; this entry tracks what is still open.
- p12_rally_front still has two false swings (116.2 s, 127.3 s).
- p12_rally_front still has two forehands the pose cannot read (88.7 s, 101.2 s).
- The four undetected backhands on p12_rally_front are still open.
- The two false serves on p12_rally_front (108.6 s and 119.8 s) are still open.
- Commits now use the GitHub noreply address so they count on the contribution graph.
- Next up: film the same player closer and add the clip to held-out.

## 2026-11-28

- No pipeline changes today; this entry tracks what is still open.
- No entry on 2026-11-27; nothing changed that day.
- p12_rally_front still has two false swings (116.2 s, 127.3 s).
- p12_rally_front still has two forehands the pose cannot read (88.7 s, 101.2 s).
- The four undetected backhands on p12_rally_front are still open.
- The two false serves on p12_rally_front (108.6 s and 119.8 s) are still open.
- Open on p12_rally_front in total: 2 false swings, 2 unread forehands, 4 undetected backhands, 2 false serves.
- Tune false swings stand at 15 after the up-and-down fix (PR #6).
- The small-player problems have been in VALIDATION next steps since 2026-11-23.
- README test and evaluation-set counts were last brought up to date on 2026-11-24 (PR #9).
- Filming reminder: the player should fill at least a third of the frame height, at 60 fps.
- The closer clip of the same player is still the main thing blocking the small-player work.
- Next up:
  - Film the same player closer, using the filming tip above.
  - Add the clip to held-out.
  - Run the evaluation on it and compare with p12_rally_front.
  - Log the result here and in VALIDATION.md.

## 2026-11-30

- No pipeline changes today; this entry tracks the app changes and what is still open.
- No entry on 2026-11-29; nothing changed that day.
- The interface was restyled in a cleaner, Apple-like look (PR #13, merged 2026-11-28).
- The top bar is now translucent and stays at the top of the page, with the current page highlighted.
- "Sessions" now stays highlighted while a single session is open.
- The Home hero uses icons instead of emoji.
- Colour is now kept for meaning only: forehand, backhand, serve and status tags.
- Dark mode was checked on Home, the progress view and a session page.
- Session pages no longer scroll sideways at phone width (375 px).
- On phones the session video stays in view while scrolling the findings.
- The footer now sits at the bottom of short pages instead of mid-screen.
- The restyle kept the existing class names; only the nav and the Home hero changed markup.
- Not yet reviewed in dark mode or at phone width: Capture, Compare, Duo, Review and Privacy.
- p12_rally_front still has two false swings (116.2 s, 127.3 s).
- p12_rally_front still has two forehands the pose cannot read (88.7 s, 101.2 s).
- The four undetected backhands on p12_rally_front are still open.
- The two false serves on p12_rally_front (108.6 s and 119.8 s) are still open.
- Open on p12_rally_front in total: 2 false swings, 2 unread forehands, 4 undetected backhands, 2 false serves.
- Tune false swings stand at 15 after the up-and-down fix (PR #6).
- Filming reminder: the player should fill at least a third of the frame height, at 60 fps.
- The closer clip of the same player is still the main thing blocking the small-player work.
- Next up:
  - Film the same player closer and add the clip to held-out.
  - Run the evaluation on it and compare with p12_rally_front.
  - Check the remaining pages in dark mode and at phone width.

## 2026-12-01

- No pipeline changes today; this entry tracks what is still open.
- The 2026-11-30 entry was merged in PR #14.
- No backend or frontend changes today.
- No changes to the evaluation set today.
- The restyle from PR #13 is unchanged since 2026-11-30.
- Capture, Compare, Duo, Review and Privacy still need a dark mode check.
- The same five pages still need a check at phone width (375 px).
- p12_rally_front still has two false swings (116.2 s, 127.3 s).
- p12_rally_front still has two forehands the pose cannot read (88.7 s, 101.2 s).
- The four undetected backhands on p12_rally_front are still open.
- The two false serves on p12_rally_front (108.6 s and 119.8 s) are still open.
- Open on p12_rally_front in total: 2 false swings, 2 unread forehands, 4 undetected backhands, 2 false serves.
- Tune false swings stand at 15 after the up-and-down fix (PR #6).
- The small-player problems have been in VALIDATION next steps since 2026-11-23.
- README test and evaluation-set counts were last brought up to date on 2026-11-24 (PR #9).
- Commits have used the GitHub noreply address since 2026-11-25.
- Filming reminder: the player should fill at least a third of the frame height, at 60 fps.
- The closer clip of the same player is still the main thing blocking the small-player work.
- Next up:
  - Film the same player closer, using the filming tip above.
  - Add the clip to held-out.
  - Run the evaluation on it and compare with p12_rally_front.
  - Log the result here and in VALIDATION.md.
  - Check Capture and Compare in dark mode and at phone width.
  - Check Duo and Review in dark mode and at phone width.
  - Check Privacy in dark mode and at phone width.
  - Log the page review results here.

## 2026-12-02

- No pipeline changes today; this entry tracks what is still open.
- The 2026-12-01 entry was merged in PR #15.
- No backend or frontend changes today.
- No changes to the evaluation set today.
- The restyle from PR #13 is unchanged since 2026-11-30.
- Capture, Compare, Duo, Review and Privacy still need a dark mode check.
- The same five pages still need a check at phone width (375 px).
- p12_rally_front still has two false swings (116.2 s, 127.3 s).
- p12_rally_front still has two forehands the pose cannot read (88.7 s, 101.2 s).
- The four undetected backhands on p12_rally_front are still open.
- The two false serves on p12_rally_front (108.6 s and 119.8 s) are still open.
- Open on p12_rally_front in total: 2 false swings, 2 unread forehands, 4 undetected backhands, 2 false serves.
- Tune false swings stand at 15 after the up-and-down fix (PR #6).
- The small-player problems have been in VALIDATION next steps since 2026-11-23.
- README test and evaluation-set counts were last brought up to date on 2026-11-24 (PR #9).
- Commits have used the GitHub noreply address since 2026-11-25.
- Filming reminder: the player should fill at least a third of the frame height, at 60 fps.
- The closer clip of the same player is still the main thing blocking the small-player work.
- Next up:
  - Film the same player closer, using the filming tip above.
  - Add the clip to held-out and compare its evaluation with p12_rally_front.
  - Log the result here and in VALIDATION.md.
  - Check the five pages above in dark mode and at phone width, and log the results here.

## 2026-12-03

- No pipeline changes today; this entry tracks what is still open.
- The 2026-12-02 entry was merged in PR #16.
- No backend or frontend changes today.
- No changes to the evaluation set today.
- The restyle from PR #13 is unchanged since 2026-11-30.
- Capture, Compare, Duo, Review and Privacy still need a dark mode check.
- The same five pages still need a check at phone width (375 px).
- p12_rally_front still has two false swings (116.2 s, 127.3 s).
- p12_rally_front still has two forehands the pose cannot read (88.7 s, 101.2 s).
- The four undetected backhands on p12_rally_front are still open.
- The two false serves on p12_rally_front (108.6 s and 119.8 s) are still open.
- Open on p12_rally_front in total: 2 false swings, 2 unread forehands, 4 undetected backhands, 2 false serves.
- Tune false swings stand at 15 after the up-and-down fix (PR #6).
- The small-player problems have been in VALIDATION next steps since 2026-11-23 (10 days).
- README test and evaluation-set counts were last brought up to date on 2026-11-24 (PR #9).
- Commits have used the GitHub noreply address since 2026-11-25.
- Filming reminder: the player should fill at least a third of the frame height, at 60 fps.
- The closer clip of the same player is still the main thing blocking the small-player work.
- Next up:
  - Film the same player closer, using the filming tip above.
  - Add the clip to held-out and compare its evaluation with p12_rally_front.
  - Log the result here and in VALIDATION.md.
  - Check the five pages above in dark mode and at phone width, and log the results here.

## 2026-12-04

- No pipeline changes today; this entry tracks what is still open.
- The 2026-12-03 entry was merged in PR #17.
- No backend or frontend changes today.
- No changes to the evaluation set today.
- The restyle from PR #13 is unchanged since 2026-11-30.
- Capture, Compare, Duo, Review and Privacy still need a dark mode check.
- The same five pages still need a check at phone width (375 px).
- p12_rally_front still has two false swings (116.2 s, 127.3 s).
- p12_rally_front still has two forehands the pose cannot read (88.7 s, 101.2 s).
- The four undetected backhands on p12_rally_front are still open.
- The two false serves on p12_rally_front (108.6 s and 119.8 s) are still open.
- Open on p12_rally_front in total: 2 false swings, 2 unread forehands, 4 undetected backhands, 2 false serves.
- Tune false swings stand at 15 after the up-and-down fix (PR #6).
- The small-player problems have been in VALIDATION next steps since 2026-11-23 (11 days).
- README test and evaluation-set counts were last brought up to date on 2026-11-24 (PR #9).
- Commits have used the GitHub noreply address since 2026-11-25.
- Filming reminder: the player should fill at least a third of the frame height, at 60 fps.
- The closer clip of the same player is still the main thing blocking the small-player work.
- Next up:
  - Film the same player closer, using the filming tip above.
  - Add the clip to held-out and compare its evaluation with p12_rally_front.
  - Log the result here and in VALIDATION.md.
  - Check the five pages above in dark mode and at phone width, and log the results here.

## 2026-12-07

- No pipeline changes today; this entry tracks what is still open.
- The 2026-12-04 entry was merged in PR #18.
- No progress entries were logged on 2026-12-05 or 2026-12-06.
- Backend CI broke after opentelemetry-api 1.46.0 changed get_logger(), which FastAPI 0.165.1's telemetry still calls the old way (22 failed tests, 9 errors).
- PR #19 pins opentelemetry-api<1.46; backend and frontend checks pass on it (219 backend tests pass locally).
- No frontend changes today.
- No changes to the evaluation set today.
- The restyle from PR #13 is unchanged since 2026-11-30.
- Capture, Compare, Duo, Review and Privacy still need a dark mode check.
- The same five pages still need a check at phone width (375 px).
- p12_rally_front still has two false swings (116.2 s, 127.3 s).
- p12_rally_front still has two forehands the pose cannot read (88.7 s, 101.2 s).
- The four undetected backhands on p12_rally_front are still open.
- The two false serves on p12_rally_front (108.6 s and 119.8 s) are still open.
- The small-player problems have been in VALIDATION next steps since 2026-11-23 (14 days).
- Next up:
  - Merge PR #19 so main's backend CI is green again.
  - Film the same player closer (at least a third of the frame height, 60 fps).
  - Add the clip to held-out and compare its evaluation with p12_rally_front.
  - Check the five pages above in dark mode and at phone width, and log the results here.

## 2026-12-08

- No pipeline changes today; this entry tracks what is still open.
- The 2026-12-07 entry is in PR #20; its checks pass and it is not merged yet.
- PR #19 (opentelemetry-api<1.46) is still open; its backend and frontend checks pass.
- PR #19 changes one line, in backend/requirements.txt.
- Main's last CI run, on the PR #18 merge (2026-12-04), failed; nothing has run on main since.
- No backend changes today.
- No frontend changes today.
- No changes to the evaluation set today.
- The README test count (219) still matches the backend suite.
- The evaluation set is still 59 labelled clips, plus 4 unlabelled.
- Tune: 46 labelled clips, 133 swings.
- Held-out: 13 labelled clips, 45 swings.
- The restyle from PR #13 is unchanged since 2026-11-30.
- Capture, Compare, Duo, Review and Privacy still need a dark mode check.
- The same five pages still need a check at phone width (375 px).
- p12_rally_front still has two false swings (116.2 s, 127.3 s).
- p12_rally_front still has two forehands the pose cannot read (88.7 s, 101.2 s).
- The four undetected backhands on p12_rally_front are still open.
- The two false serves on p12_rally_front (108.6 s and 119.8 s) are still open.
- Open on p12_rally_front in total: 2 false swings, 2 unread forehands, 4 undetected backhands, 2 false serves.
- Tune false swings stand at 15 after the up-and-down fix (PR #6).
- The small-player problems have been in VALIDATION next steps since 2026-11-23 (15 days).
- Commits have used the GitHub noreply address since 2026-11-25.
- Filming reminder: the player should fill at least a third of the frame height, at 60 fps.
- The closer clip of the same player is still the main thing blocking the small-player work.
- Next up:
  - Merge PR #19, then PR #20, so main's backend CI is green again.
  - Film the same player closer and compare its held-out evaluation with p12_rally_front.
  - Check the five pages above in dark mode and at phone width, and log the results here.

## 2026-12-09

- No pipeline changes today; this entry tracks what is still open.
- PRs #19, #20 and #21 were all merged on 2026-12-08.
- Main now pins opentelemetry-api<1.46 in backend/requirements.txt.
- Main's backend CI is green again: the runs on the #20 and #21 merges passed.
- The run on the #19 merge was cancelled when #20 merged four seconds later.
- No backend changes today.
- No frontend changes today.
- No changes to the evaluation set today.
- The evaluation set is still 59 labelled clips (46 tune, 13 held-out), plus 4 unlabelled.
- The restyle from PR #13 is unchanged since 2026-11-30.
- Capture, Compare, Duo, Review and Privacy still need a dark mode check and a phone width (375 px) check.
- Open on p12_rally_front: 2 false swings, 2 unread forehands, 4 undetected backhands, 2 false serves.
- The small-player problems have been in VALIDATION next steps since 2026-11-23 (16 days).
- The closer clip of the same player is still the main thing blocking the small-player work.
- Next up:
  - Film the same player closer (at least a third of the frame height, 60 fps).
  - Add the clip to held-out and compare its evaluation with p12_rally_front.
  - Check the five pages above in dark mode and at phone width, and log the results here.

## 2026-12-12

- No pipeline changes today; this entry tracks what is still open.
- The 2026-12-09 entry is on branch daily-2026-12-09 and has not been pushed yet.
- Nothing has merged into main since PR #21 (2026-12-08).
- Main's last CI run, on the #21 merge, passed.
- No backend changes today.
- No frontend changes today.
- No changes to the evaluation set today.
- The README still lists 219 backend tests; no backend code has changed since.
- The evaluation set is still 59 labelled clips (46 tune, 13 held-out), plus 4 unlabelled.
- The restyle from PR #13 is unchanged since 2026-11-30.
- Capture, Compare, Duo, Review and Privacy still need a dark mode check.
- The same five pages still need a check at phone width (375 px).
- Open on p12_rally_front: 2 false swings, 2 unread forehands, 4 undetected backhands, 2 false serves.
- The small-player problems have been in VALIDATION next steps since 2026-11-23 (19 days).
- The closer clip of the same player is still the main thing blocking the small-player work.
- Next up:
  - Push the 2026-12-09 and 2026-12-12 entries and merge them into main.
  - Film the same player closer and compare its held-out evaluation with p12_rally_front.
  - Check the five pages above in dark mode and at phone width, and log the results here.

## 2026-12-21

- Capture, Compare, Duo, Review and Privacy were checked in light and dark mode at phone width (375 px), open since 2026-11-30.
- None of them scrolls sideways; text on them, Home, Progress and a session page now meets 4.5:1 contrast in both modes.
- The check used two synthetic demo sessions and a simulated camera, not a real phone.
- Fixed in dark mode: white slider tracks, an invisible selected segment and dim checklist ticks.
- Fixed in light mode: faint and muted text, and the forehand and backhand tags, were below 4.5:1.
- Compare and Progress tables now scroll on phones instead of squeezing, and Compare keeps session titles in their own case.
- Fixed: leaving Capture while recording uploaded the unfinished clip.
- Fixed: the camera error stayed on screen after a camera opened, and steadiness was reported as being checked with no camera.
- Your data and Progress now say so when loading or deleting fails.
- Selected buttons, upload progress, the Duo slider and the Review comment boxes are now announced to screen readers.
- No pipeline or evaluation set changes today; the open p12_rally_front problems are unchanged.
- Next up:
  - Try Capture on a real phone.
  - Film the same player closer and compare its held-out evaluation with p12_rally_front.

## 2026-12-22

- Home, the session page, the player and the coach and label tools were reviewed for silent failures and screen reader gaps; the 2026-12-21 review covered the other pages.
- Failed deletes, profile changes, drawings, comments and share-link revokes now say so instead of doing nothing.
- Fixed: one failed request stopped the processing page from updating until it was reloaded.
- Fixed: choosing "Change player" could not be undone without reloading.
- Fixed: marked label times were lost when saving failed, and the same motion-capture file could not be compared again with a new offset.
- Checked in the browser with a synthetic demo session and forced request failures; the motion-capture and interrupted-touch fixes were not exercised.
- No pipeline or evaluation set changes today.
- Next up is unchanged: try Capture on a real phone, and film the same player closer.
