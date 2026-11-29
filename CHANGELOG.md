# Changelog

Notable changes to `@accessible-by-default/checks`. Versions follow
[Semantic Versioning](https://semver.org). While the version starts with 0,
a minor release can change what a check reports.

## 0.6.0 (2026-11-29)

This release changes what the modal walk reports. If your tests assert exact
findings, read this list before you upgrade.

- A dialog whose own box has no size, such as a wrapper that holds only
  fixed-position content, is now found and walked while something inside it
  is shown. Before, a working modal got `modal-walk/no-dialog-opens`. A
  dialog that clips its content and folds to no height counts as closed.
- A tooltip, by `role="tooltip"` or `popover="hint"`, is no longer taken for
  the dialog, and neither is a popover that showed when the opener took
  focus. Before, a correct modal could get false failures about focus that
  never left it.
- A new `dialog` option names the dialog, for a modal with no dialog role.
  Without it, `modal-walk/no-dialog-opens` now says that nothing the check
  recognises opened, and points to the option.
- When the first Escape leaves the dialog open, the walk presses Escape once
  more, because the first may only close a tooltip or a menu inside it.
  Before, it warned `modal-walk/escape-does-not-close` and stopped, so a
  fault in focus return was missed. Such a modal can now get
  `modal-walk/focus-does-not-return`. A dialog that Escape never closes takes
  one more `timeout` to get its warning.
- `walkModal` and `toOpenADialogThatHoldsFocus` throw an error when the
  opener, `close` or `returnTo` matches no element within 5 seconds. Before,
  they waited without end.
- Tested with Playwright 1.65.1, whose Firefox starts on macOS 27. The engine
  notes keep the setting for 1.64.

## 0.5.0 (2026-11-03)

This release changes what the checks report. If your tests assert exact
findings, read this list before you upgrade.

- The checks now wait for a widget after each press, up to a new `timeout`
  option, 1000 milliseconds by default. Before, they read once, so a correct
  widget that reacted a little late got a false finding: a modal that opened
  300 milliseconds after Enter got `modal-walk/no-dialog-opens`, and a toggle
  that updated 200 milliseconds after a press got
  `expanded-state/pointer-only`. A state and a target that agree a moment
  apart are no longer a contradiction. The next key is pressed only after the
  wait, so a slow Enter is not cancelled by a Space.
- A modal that closes late is now walked to the end. Before, it got a false
  `modal-walk/escape-does-not-close` and the walk stopped, so a fault in focus
  return was missed. Such a modal can now get
  `modal-walk/focus-does-not-return`.
- Putting widgets back waits for a slow Escape before pressing a toggle again.
- A control that does not change now uses the whole wait for each key, so a
  page of them takes longer. One page of 9 menus went from 5 to 21 seconds.
  Scope the check, or lower `timeout`.

## 0.4.1 (2026-11-01)

- A toggle that is not rendered, such as a hamburger hidden on desktop, is no
  longer compared with its target. Before, it failed
  `expanded-state/state-contradicts-target` beside a menu that was rightly
  visible. A toggle that is only transparent or clipped is still compared,
  because a screen reader still gets it.

## 0.4.0 (2026-11-01)

This release changes what the checks report. If your tests assert exact
findings, read this list before you upgrade.

- An error that sits directly among several fields and is tied to none of
  them now gets the warning `error-association/error-among-several-fields`.
  Before, a form with no wrapper around each field passed this half of the
  check without a word. The finding names the error and no field, because
  the markup does not say which field it belongs to, and a message about the
  whole form looks the same.
- A button or link with `error` in its class, such as `btn-error`, is no
  longer taken for an error message. Before, one beside a single field failed
  that field with `error-association/visible-error-is-not-tied`.
- The README has a Quick start, from an empty folder to a first result, and
  says where warnings on a passing test appear: not in the terminal, but in
  the HTML report.
- The engine notes cover Playwright 1.64's Firefox failing to start on
  macOS 27, and the setting that fixes it.

## 0.3.0 (2026-11-01)

This release changes what the checks report. If your tests assert exact
findings, read this list before you upgrade.

- A rendered element with `aria-expanded` that has no `role` attribute and is
  not a native control or a table row or cell, such as a `div` with a click
  handler, is now reported. Before, it was compared at rest and then passed,
  however it behaved. It is still never pressed: nothing in the markup says
  what a press on it would do. If it names a target on the page, it gets the
  failure `expanded-state/toggle-has-no-role`. If it does not, it may be a
  toggle or a stray attribute, so it gets the warning
  `expanded-state/state-has-no-role`. A custom element is left out, because
  `ElementInternals` can give it a role that a page cannot read, and so is an
  element under `inert` or `aria-hidden="true"`.
- If nothing changed and Playwright could not click the control, it now gets
  the warning `expanded-state/could-not-click`. Before, the failed click was
  ignored and the warning `expanded-state/press-changes-nothing` said that
  clicking had changed nothing, although no click had landed. This covers a
  toggle under an overlay and a toggle behind an open modal dialog.
- A control that Enter hides, disables or takes focus from keeps
  `expanded-state/press-changes-nothing`, and `what` now says which key was
  pressed and that it was left out of reach. Before, it claimed a Space press
  and a click that had not happened.
- `modal-walk/no-dialog-opens` now says what was tried. Before, it said a
  click had opened nothing when no click had landed, and that Enter had opened
  nothing when the opener could not take focus, so Enter was never pressed.

## 0.2.0 (2026-10-28)

This release changes what the checks report. If your tests assert exact
findings, read this list before you upgrade.

- Every finding has a `code`, such as `modal-walk/escape-does-not-close`, that
  stays the same between versions. Match on it instead of the `what` text.
  A matcher ends each finding it lists with its code, in a failure message
  and in an `accessibility warning` annotation, and the README lists every
  code. `FindingCode` is exported.
- The modal walk now catches focus that reaches the page behind a dialog and
  is blurred by a script at once, leaving nothing focused
  (`modal-walk/tab-reaches-page-behind`). Before, Chromium and Firefox missed
  it. A script that moves focus straight back into the dialog still passes.
  The walk listens for both `focus` and `focusin`, so a page that stops one
  of them cannot hide the leak.
- The modal walk warns when an inert element behind the dialog takes focus
  and loses it at once (`modal-walk/blank-stop-behind-dialog`), a browser bug
  that Chromium shows with a CSS carousel's `::scroll-marker`, and WebKit
  when Tab leaves a `showModal()` dialog opened from another one. Inertness
  counts from `showModal()`, the `inert` attribute and `interactivity: inert`,
  through shadow roots and slots. If the page changes an `inert`, `class` or
  `style` attribute during the press, the stop counts as the page's failure,
  unless it lies behind a `showModal()` dialog. Before, these stops passed as
  focus leaving the page, and 20 of them in a row gave a false
  `modal-walk/focus-stays-off-page` warning.
- Focus on a native modal `<dialog>` that wraps the walked dialog now counts
  as inside it. Before, Firefox and WebKit reported a `showModal()` wrapper
  around a `role="dialog"` as the page behind.
- Tab stops inside the dialog's own shadow root are found, so a dialog that
  is a shadow host no longer gets a false Escape warning.
- Content slotted into a `<dialog>` that lives in a shadow root now counts as
  inside it. Before, focus there was reported as the page behind, a false
  failure in every engine.
- The walk no longer stops with an error when the element it reports has
  been removed from the page.
- The expanded-state check matches `command` keywords in any case, and a
  `commandfor` with a known or custom (`--`) command wins over
  `popovertarget`, as in HTML.
  `commandfor` wins only when the browser resolves it on a button; on an
  `input`, or with an id it cannot resolve, `popovertarget` runs as before.
  With a missing or unknown command, or a dialog command aimed at something
  that is not a dialog, it follows the engine: HTML runs nothing, Chromium
  runs `popovertarget`. It no longer presses a button that can only show an
  open popover or only hide a closed one. These cases gave false failures
  and false warnings.
- Only an element that can activate gets a native state. A disabled button,
  or a submit button in a form, with `popovertarget` or `commandfor` gave a
  false native-state finding: the failure
  `expanded-state/aria-expanded-overrides-native-state` in Chromium, the
  warning `expanded-state/aria-expanded-contradicts-native-state` in Firefox
  and WebKit. Its `aria-expanded` is now compared with the target it names,
  so one that contradicts it is the failure
  `expanded-state/state-contradicts-target` in every engine.
- Putting widgets back never presses a control the check did not assess.
  Before, it could run a custom command, such as one that empties a list.
- An invoker inside its own popover's shadow tree now counts as inside it,
  as Chromium treats it. A contradicting `aria-expanded` there is now the
  failure `expanded-state/state-contradicts-target`, not the warning about a
  native invoker.
- A control that cannot take focus and changes nothing when clicked is now
  described as such, instead of as pressed with Enter and Space.
- In Firefox, focus is given back after the check when the last pressed
  invoker sits in a shadow root. Focus that started on an SVG element is
  given back too, and focus that started in a closed shadow root is no longer
  left on a widget the check pressed.

## 0.1.1 (2026-10-28)

- Published from GitHub Actions through npm trusted publishing, with a
  provenance statement that links the package to the commit and workflow run
  that built it. The checks themselves have not changed.

## 0.1.0 (2026-10-27)

- Three checks, each as a Playwright matcher and as a function that returns
  findings: expanded state against what is visible
  (`toHaveTruthfulExpandedState`, `findExpandedStateMismatches`), a keyboard
  walk through a modal dialog with focus return
  (`toOpenADialogThatHoldsFocus`, `walkModal`), and errors tied to their
  fields (`toHaveErrorsTiedToFields`, `findUntiedErrors`).
- Tested in Chromium, Firefox and WebKit with `@playwright/test` 1.64.1.
  Works with 1.64 or later.
- Runs on Node 20.19 or later in the 20 line, and on 22.12 or later. These
  are the releases that can `require()` an ES module.
