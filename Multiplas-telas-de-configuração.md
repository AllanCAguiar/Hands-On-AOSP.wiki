## 1. Enum de Tipos da Tela de Padrão de Bloqueio

O enum `Stage` representa os diferentes estágios da tela de configuração do padrão de bloqueio.
Cada tipo define o estado atual do fluxo de criação do padrão, controlando textos, botões e comportamentos da interface.

**Caminho no código-fonte:**

```
packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java
```

```java
/**
 * Mantém o controle interno de qual estágio o usuário está
 * durante a escolha do padrão de bloqueio.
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
            LeftButtonMode.Gone, RightButtonMode.Ok,
            ID_EMPTY_MESSAGE, false),

    ChoiceTooShort(
            R.string.lockpattern_recording_incorrect_too_short,
            R.string.lockpattern_recording_incorrect_too_short,
            LeftButtonMode.Retry, RightButtonMode.ContinueDisabled,
            ID_EMPTY_MESSAGE, true),

    FirstChoiceValid(
            R.string.lockpattern_pattern_entered_header,
            R.string.lockpattern_pattern_entered_header,
            LeftButtonMode.Retry, RightButtonMode.Continue,
            ID_EMPTY_MESSAGE, false),

    NeedToConfirm(
            R.string.lockpattern_need_to_confirm,
            R.string.lockpattern_need_to_confirm,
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
            LeftButtonMode.Gone, RightButtonMode.Confirm,
            ID_EMPTY_MESSAGE, false);

    ...
}
```

O enum define sete estágios principais do fluxo:

1. **Introduction** – tela inicial que apresenta as instruções para criar o padrão.
2. **HelpScreen** – mostra instruções visuais de como desenhar o padrão.
3. **ChoiceTooShort** – informa que o padrão criado é muito curto.
4. **FirstChoiceValid** – indica que o primeiro padrão é válido.
5. **NeedToConfirm** – solicita que o usuário repita o padrão para confirmação.
6. **ConfirmWrong** – exibe erro quando o padrão de confirmação não corresponde ao inicial.
7. **ChoiceConfirmed** – indica que o padrão foi confirmado com sucesso.

---

## 2. Função que Utiliza o Enum para Atualizar a Tela

A função `updateStage(Stage stage)` é responsável por atualizar a interface conforme o estágio atual do fluxo.
Ela ajusta textos, cores, botões e o estado do componente de desenho do padrão (`LockPatternView`).

**Caminho no código-fonte:**

```
packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java
```

```java
/**
 * Atualiza as mensagens, botões e comportamento da tela
 * de acordo com o estágio atual do processo de configuração
 * do padrão de bloqueio.
 *
 * @param stage estágio atual da configuração
 */
protected void updateStage(Stage stage) {
    final Stage previousStage = mUiStage;
    final GlifLayout layout = getActivity().findViewById(R.id.setup_wizard_layout);
    mUiStage = stage;

    // Atualiza textos do cabeçalho e rodapé
    if (stage == Stage.ChoiceTooShort) {
        layout.setDescriptionText(getResources().getString(
                stage.headerMessage,
                LockPatternUtils.MIN_LOCK_PATTERN_SIZE));
    } else {
        layout.setDescriptionText(stage.headerMessage);
    }

    mFooterText.setText(stage.footerMessage == ID_EMPTY_MESSAGE ? "" : stage.footerMessage);

    // Define a cor do texto de acordo com o estado
    if (stage == Stage.ConfirmWrong || stage == Stage.ChoiceTooShort) {
        TypedValue typedValue = new TypedValue();
        Theme theme = getActivity().getTheme();
        theme.resolveAttribute(androidx.appcompat.R.attr.colorError, typedValue, true);
        mHeaderText.setTextColor(typedValue.data);
    } else if (mDefaultHeaderColorList != null) {
        mHeaderText.setTextColor(mDefaultHeaderColorList);
    }

    // Atualiza o cabeçalho em estágios específicos
    if (stage == Stage.ConfirmWrong || stage == Stage.NeedToConfirm) {
        layout.setHeaderText(R.string.lockpassword_draw_your_pattern_again_header);
    }

    updateFooterLeftButton(stage);
    setRightButtonText(stage.rightMode.text);
    setRightButtonEnabled(stage.rightMode.enabled);

    // Controla se o usuário pode desenhar o padrão
    if (stage.patternEnabled) {
        mLockPatternView.enableInput();
    } else {
        mLockPatternView.disableInput();
    }

    // Ajusta o estado visual do LockPatternView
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

    // Suporte à acessibilidade
    if (previousStage != stage || announceAlways) {
        if (stage == Stage.NeedToConfirm) {
            mHeaderText.requestAccessibilityFocus();
        } else {
            mHeaderText.announceForAccessibility(mHeaderText.getText());
        }
    }
}
```

---

## 3. Máquina de Estados – Fluxo da Tela de Padrão de Bloqueio

A imagem abaixo representa a máquina de estados derivada da análise do código acima, mostrando as possíveis transições entre os estágios durante a configuração do padrão:

<img width="1200" height="500" alt="state_diagram_lock_pattern" src="https://github.com/user-attachments/assets/697a14ac-1b36-4824-b7f8-00b3a18d6120" />

---

## 4. Equipe Responsável e Contribuições

* **Dayvson dos Santos Silva**

  * Realizou a análise do código-fonte utilizando os comandos `find` e `grep` no repositório AOSP.
  * Identificou e documentou o enum `Stage` e sua função associada.
  * Criou a máquina de estados representando os fluxos de transição da tela de configuração do padrão de bloqueio.
