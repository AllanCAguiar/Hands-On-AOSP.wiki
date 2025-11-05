## Enum de tipos para tela de padrão de bloqueio

Caminho para os tipos de telas de padrão de bloqueio, o enuma se chama Stage e por sua vez possui 7 tipos como mensionado na tarefa.

```
packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java
```

```java
/**
  * Keep track internally of where the user is in choosing a pattern.
  */
protected enum Stage {

    Introduction(
            R.string.lock_settings_picker_biometrics_added_security_message,
            R.string.lockpassword_choose_your_pattern_description,
            LeftButtonMode.Gone, RightButtonMode.ContinueDisabled,
            ID_EMPTY_MESSAGE, true),
    HelpScreen(
            R.string.lockpattern_settings_help_how_to_record,
            R.string.lockpattern_settings_help_how_to_record,
            LeftButtonMode.Gone, RightButtonMode.Ok, ID_EMPTY_MESSAGE, false),
    ChoiceTooShort(
            R.string.lockpattern_recording_incorrect_too_short,
            R.string.lockpattern_recording_incorrect_too_short,
            LeftButtonMode.Retry, RightButtonMode.ContinueDisabled,
            ID_EMPTY_MESSAGE, true),
    FirstChoiceValid(
            R.string.lockpattern_pattern_entered_header,
            R.string.lockpattern_pattern_entered_header,
            LeftButtonMode.Retry, RightButtonMode.Continue, ID_EMPTY_MESSAGE, false),
    NeedToConfirm(
            R.string.lockpattern_need_to_confirm, R.string.lockpattern_need_to_confirm,
            LeftButtonMode.Gone, RightButtonMode.ConfirmDisabled,
            ID_EMPTY_MESSAGE, true),
    ConfirmWrong(
            R.string.lockpattern_need_to_unlock_wrong,
            R.string.lockpattern_need_to_unlock_wrong,
            LeftButtonMode.Gone, RightButtonMode.ConfirmDisabled,
            ID_EMPTY_MESSAGE, true),
    ChoiceConfirmed(
            R.string.lockpattern_pattern_confirmed_header,
            R.string.lockpattern_pattern_confirmed_header,
            LeftButtonMode.Gone, RightButtonMode.Confirm, ID_EMPTY_MESSAGE, false);

    ...

}
```

## Funcao que usa o enum de tipos para alterar a tela

Esta funcao implementa um listener que reage ao 

```
packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java
```

```java
/**
  * Updates the messages and buttons appropriate to what stage the user
  * is at in choosing a view.  This doesn't handle clearing out the pattern;
  * the pattern is expected to be in the right state.
  * @param stage
  */
protected void updateStage(Stage stage) {
    final Stage previousStage = mUiStage;
    final GlifLayout layout = getActivity().findViewById(R.id.setup_wizard_layout);
    mUiStage = stage;

    // header text, footer text, visibility and
    // enabled state all known from the stage
    if (stage == Stage.ChoiceTooShort) {
        layout.setDescriptionText(
                getResources().getString(
                        stage.headerMessage,
                        LockPatternUtils.MIN_LOCK_PATTERN_SIZE));
    } else {
        layout.setDescriptionText(stage.headerMessage);
    }

    if (stage.footerMessage == ID_EMPTY_MESSAGE) {
        mFooterText.setText("");
    } else {
        mFooterText.setText(stage.footerMessage);
    }

    if (stage == Stage.ConfirmWrong || stage == Stage.ChoiceTooShort) {
        TypedValue typedValue = new TypedValue();
        Theme theme = getActivity().getTheme();
        theme.resolveAttribute(androidx.appcompat.R.attr.colorError, typedValue, true);
        mHeaderText.setTextColor(typedValue.data);
    } else if (mDefaultHeaderColorList != null) {
        mHeaderText.setTextColor(mDefaultHeaderColorList);
    }


    if (stage == Stage.ConfirmWrong || stage == Stage.NeedToConfirm) {
        layout.setHeaderText(R.string.lockpassword_draw_your_pattern_again_header);
    }

    updateFooterLeftButton(stage);

    setRightButtonText(stage.rightMode.text);
    setRightButtonEnabled(stage.rightMode.enabled);

    // same for whether the pattern is enabled
    if (stage.patternEnabled) {
        mLockPatternView.enableInput();
    } else {
        mLockPatternView.disableInput();
    }

    // the rest of the stuff varies enough that it is easier just to handle
    // on a case by case basis.
    mLockPatternView.setDisplayMode(DisplayMode.Correct);
    boolean announceAlways = false;

    switch (mUiStage) {
        case Introduction:
            mLockPatternView.clearPattern();
            break;
        case HelpScreen:
            mLockPatternView.setPattern(DisplayMode.Animate, mAnimatePattern);
            break;
        case ChoiceTooShort:
        case ConfirmWrong:
            mLockPatternView.setDisplayMode(DisplayMode.Wrong);
            postClearPatternRunnable();
            announceAlways = true;
            break;
        case FirstChoiceValid:
            break;
        case NeedToConfirm:
            mLockPatternView.clearPattern();
            break;
        case ChoiceConfirmed:
            break;
    }

    // If the stage changed, announce the header for accessibility. This
    // is a no-op when accessibility is disabled.
    if (previousStage != stage || announceAlways) {
        if (stage == Stage.NeedToConfirm) {
            // If the Stage is NeedToConfirm, move the a11y focus to the header.
            mHeaderText.requestAccessibilityFocus();
        } else {
            mHeaderText.announceForAccessibility(mHeaderText.getText());
        }
    }
}
```

## Desenhe uma máquina de estados que representa as possiveis variações dessa tela de configuração.
<img width="3800" height="500" alt="state_diagram_lock_pattern" src="https://github.com/user-attachments/assets/697a14ac-1b36-4824-b7f8-00b3a18d6120" />



## Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)

- Dayvson dos Santos Silva
    - Elaborou e executou as buscas no codigo fonte usando find e grep no repositorio do AOSP
    - Criou a maquina de estados