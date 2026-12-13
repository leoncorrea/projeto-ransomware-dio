# 🔐 Ransomware Didático (Projeto DIO)

Exercício **educacional** de criptografia simétrica em Python, desenvolvido como desafio de bootcamp. O projeto demonstra, de forma didática, como arquivos podem ser cifrados e decifrados — base para entender a mecânica de ransomwares e, principalmente, como se **defender** deles.

> ⚠️ **Aviso**: conteúdo estritamente educacional, para uso em ambiente de laboratório controlado e autorizado. Nunca utilize contra sistemas de terceiros. O autor não se responsabiliza por uso indevido.

## 🎯 O que o projeto demonstra

- Cifragem e decifragem de arquivos com criptografia simétrica (AES em modo CTR, via `pyaes`).
- Fluxo completo de "cifrar → armazenar → decifrar" sobre um arquivo de teste.
- Conceitos de confidencialidade de dados aplicados na prática.

## 🛠️ Tecnologias

- Python 3
- [pyaes](https://pypi.org/project/pyaes/)

## 🚀 Como executar (em laboratório)

```bash
pip install pyaes

# cifra o arquivo teste.txt
python encrypter.py

# recupera o arquivo original
python decrypter.py
```

## 📂 Estrutura

| Arquivo | Descrição |
| --- | --- |
| `encrypter.py` | Cifra o arquivo de teste |
| `decrypter.py` | Decifra o arquivo de teste |
| `teste.txt` | Arquivo de exemplo |

## 📄 Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).

---

Desenvolvido por [Leon Correa](https://github.com/leoncorrea) como estudo de Cibersegurança.
