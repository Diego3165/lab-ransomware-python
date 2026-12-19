


# Simulação de Ransomware em Python

> **Aviso legal e ético:** Projeto desenvolvido exclusivamente para fins educacionais em ambiente virtualizado e isolado (VM), sem uso em sistemas reais ou terceiros.

## O que é um Ransomware?
O **ransomware** é um tipo de malware (software malicioso) que sequestra os dados da vítima geralmente usando criptografia para impedir o acesso a arquivos ou sistemas. Após bloquear os dados, o atacante exibe uma nota exigindo um pagamento (resgate) em troca da chave de descriptografia.

## Minha Experiência e Objetivo
Minha intenção com este projeto desenvolvido no contexto do laboratório *Simulando um Malware de Captura de Dados Simples em Python* da **DIO** foi entender, na prática, como um ransomware funciona por baixo dos panos. Em vez de apenas ler a teoria, quis montar e testar o ciclo completo em uma máquina virtual isolada para enxergar exatamente como a chave é gerada, como os arquivos são localizados e alterados, e como o processo de recuperação acontece.


---

## Ambiente Utilizado
* **Sistema operacional:** Windows 11 em máquina virtual isolada (Oracle VirtualBox) com snapshot prévio
* **Linguagem:** Python 3.13
* **Biblioteca principal:** [`cryptography`](https://cryptography.io/) (módulo `Fernet` para criptografia simétrica)
* **Editor:** Visual Studio Code (VS Code)

---


## Estrutura do Repositório
```text
ransomware/
├── virus.py                # Simulação: gera chave, criptografa test_files/ e cria nota
├── descriptografar.py      # Recuperação: reverte test_files/ usando chave.key
└── test_files/
    ├── dados_confidenciais # Arquivo fictício de teste
    └── senhas.txt          # Arquivo fictício de teste
