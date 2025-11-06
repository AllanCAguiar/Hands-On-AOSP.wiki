## Como encontramos o código fonte
Olhei o enum encontrado na atividade 2.1 para saber qual é o nome desse tipo de desbloqueio

O desbloqueio é chamado de Pattern


Pesquisei por PatternView para encontrar a view desse tipo de desbloqueio

Caminho do View:
```
frameworks/base/core/java/com/android/internal/widget/LockPatternView.java
```
Esse é o código que define o comportamento do grid 3x3

Procurei o Listener usando nessa View que chama o método que faz a comparação

<img width="347" height="92" alt="image" src="https://github.com/user-attachments/assets/e12ad097-38bd-4b27-b14e-c1cacadf1490" />

Achei esse método e procurei a implementação dele

Caminho da implementação do método:
```
packages/apps/Settings/src/com/android/settings/password/ConfirmLockPattern.java
```

<img width="644" height="615" alt="image" src="https://github.com/user-attachments/assets/4c05faf0-a31b-42b5-8e9d-30a8f34a2a23" />

Nessa implementação, encontrei um método que faz a checagem do padrão, o startCheckPattern

<img width="636" height="435" alt="image" src="https://github.com/user-attachments/assets/b230a10c-c7a3-4cc3-8834-1706b9334ee9" />

E o startCheckPattern chama o LockPatternChecker.checkCredential para fazer a comparação 

Caminho do LockPatternChecker:
```
frameworks/base/core/java/com/android/internal/widget/LockPatternChecker.java
```

<img width="687" height="559" alt="image" src="https://github.com/user-attachments/assets/3276d33f-678a-4c89-82e4-36d6fca07308" />

E o LockPatternChecker.checkCredential chama o utils.checkCredential para fazer a comparação, o utils é da classe LockPatternUtils

Caminho do LockPatternUtils:

```
frameworks/base/core/java/com/android/internal/widget/LockPatternUtils.java
```

<img width="672" height="352" alt="image" src="https://github.com/user-attachments/assets/4aca3441-d33b-4327-8aee-803e68f19be4" />


<img width="464" height="181" alt="image" src="https://github.com/user-attachments/assets/357aa0af-888e-4835-8b16-29381a9d4011" />

O checkCredential usa um serviço chamado "lock_settings" usando o ServiceManager e procuro por esse serviço por "LockSettingService"

Caminho do Service: 
```
frameworks/base/services/core/java/com/android/server/locksettings/LockSettingsService.java
```

<img width="675" height="217" alt="image" src="https://github.com/user-attachments/assets/51e07b20-5f83-42d5-a25c-1a42c63b7dc1" />

O checkCredential do LockSettingsService chama um método chamado doVerifyCredential

<img width="674" height="781" alt="image" src="https://github.com/user-attachments/assets/05f03a87-9faa-4489-93a7-6d38a5594fc2" />

O doVerifyCredential chama um método do mSpManager chamado unlockLskfBasedProtector

A partir desse método o código fica bem díficil de rastrear e decidi só fazer até aqui

## Responsáveis

Allan Carvalho de Aguiar - Fez a atividade inteira
