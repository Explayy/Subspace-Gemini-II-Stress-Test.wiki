## Welcome to the Subspace-Gemini-II-Stress-Test wiki!

## Subspace-Gemini-II-Stress-Test

**1) Создаем кошелек** - [Эксплорер](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2Feu-1.gemini-2a.subspace.network%2Fws#/accounts)

****2) Вписываем свои данные.****

`echo 'export SUBSPACE_NODENAME='YOUR_NODE_NAME >> $HOME/.bash_profile`

`echo 'export SUBSPACE_WALLET='YOUR_WALLET >> $HOME/.bash_profile`


**3) Используем скрипт для быстрой установки:**

`curl -s https://raw.githubusercontent.com/Explayy/Subspace-Gemini-II-Stress-Test/main/subspace.sh | bash`

_________________________________________________________________________________________________________________________

**Проверить логи ноды:**

`journalctl -u subspaced -f -o cat`

**Проверить логи фармера:**

`journalctl -u subspaced-farmer -f -o cat`

**Рестарт ноды:**

`sudo systemctl restart subspaced`

**Рестарт фармера:**

`sudo systemctl restart subspaced-farmer`
