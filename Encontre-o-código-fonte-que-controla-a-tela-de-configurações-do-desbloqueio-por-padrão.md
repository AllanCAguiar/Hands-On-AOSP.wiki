###  Explique como você descobriu os dois métodos

- Busquei pela palavra "Pattern" e analisei os resultados das buscas. Cheguei ao método updateUnlockMethodAndFinish e busquei por ele, então achei o getIntentForUnlockMethod.

### Descreva qual é a função que faz a troca de activities

A `updateUnlockMethodAndFinish` é responsável por fazer de activities

### Mostre um print e uma breve descrição da classe que controla a tela de configurações do método de desbloqueio padrão

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/49291c64-3c92-41a6-9ca6-65a17b419954" />


caminho classe: `packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java`
Basicamente, essa classe é responsável por verificar se usuário já possui um padrão, pede confirmação caso sim e então pede um novo padrão, a confirmação do novo padrão e por fim, salva.


Realizada por: Rebeca Xavier