## Enum de tipos para tela de screen

Caminho para os tipos de telas de bloqueio, o enuma se chama ScreenLockType e por sua vez possui 7 tipos como mensionado na tarefa.

```
packages/apps/Settings/src/com/android/settings/password/ScreenLockType.java
```

```java
package com.android.settings.password;

import android.app.admin.DevicePolicyManager;

/**
 * List of screen lock type options that are available in ChooseLockGeneric. Provides the key and
 * the associated quality, and also some helper functions to translate between them.
 */
public enum ScreenLockType {

    NONE(
            DevicePolicyManager.PASSWORD_QUALITY_UNSPECIFIED,
            "unlock_set_off"),
    SWIPE(
            DevicePolicyManager.PASSWORD_QUALITY_UNSPECIFIED,
            "unlock_set_none"),
    PATTERN(
            DevicePolicyManager.PASSWORD_QUALITY_SOMETHING,
            "unlock_set_pattern"),
    PIN(
            DevicePolicyManager.PASSWORD_QUALITY_NUMERIC,
            DevicePolicyManager.PASSWORD_QUALITY_NUMERIC_COMPLEX,
            "unlock_set_pin"),
    PASSWORD(
            DevicePolicyManager.PASSWORD_QUALITY_ALPHABETIC,
            DevicePolicyManager.PASSWORD_QUALITY_COMPLEX,
            "unlock_set_password"),
    MANAGED(
            DevicePolicyManager.PASSWORD_QUALITY_MANAGED,
            "unlock_set_managed");
```

## Funcao que usa o enum de tipos para alterar a tela

Esta funcao implementa um listener que reage ao 

```
packages/apps/Settings/src/com/android/settings/password/ChooseLockTypeDialogFragment.java
```

```java
    @Override
    public void onClick(DialogInterface dialogInterface, int i) {
        OnLockTypeSelectedListener listener = null;
        Fragment parentFragment = getParentFragment();
        if (parentFragment instanceof OnLockTypeSelectedListener) {
            listener = (OnLockTypeSelectedListener) parentFragment;
        } else {
            Context context = getContext();
            if (context instanceof OnLockTypeSelectedListener) {
                listener = (OnLockTypeSelectedListener) context;
            }
        }
        if (listener != null) {
            listener.onLockTypeSelected(mAdapter.getItem(i));
        }
    }

```

## Desenhe uma máquina de estados que representa as possiveis variações dessa tela de configuração.

## Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)

- Dayvson dos Santos Silva
    - Elaborou e executou as buscas no codigo fonte usando find e grep no repositorio do AOSP
    - Criou a maquina de estados