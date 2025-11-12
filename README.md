# 🕵️‍♂️ Esteganografia LSB - Ocultação e Revelação de Mensagens em Imagens

Este projeto é uma ferramenta de **esteganografia em Python**, que permite **esconder e revelar mensagens de texto em imagens** utilizando a técnica **LSB (Least Significant Bit)**.

A esteganografia é uma técnica usada para ocultar informações dentro de arquivos de mídia, tornando-as invisíveis a olho nu — neste caso, dentro dos pixels de uma imagem.

---

## 🚀 Funcionalidades

- 🔒 **Oculta mensagens de texto** em imagens (formato PNG)
- 🔍 **Revela mensagens ocultas** previamente inseridas
- 💾 **Garante a integridade da imagem original**
- 🧠 **Utiliza o método LSB (Least Significant Bit)** para inserção de dados binários
- ⚙️ **Interface via linha de comando (CLI)** com o módulo `argparse`

---

## 🧩 Como funciona

O script converte cada caractere da mensagem em **binário (8 bits)** e insere esses bits nos **bits menos significativos (LSB)** dos canais RGB de cada pixel.

O processo inverso lê os bits desses pixels, reconstrói o binário e o converte novamente em texto, revelando a mensagem escondida.

Um terminador especial (`&&&&`) é adicionado ao final da mensagem para indicar seu término durante a leitura.

---

## 💡 Exemplos de uso

### 🔹 Esconder uma mensagem

```bash
python esteganografia.py hide imagem_original.png imagem_codificada.png "Mensagem secreta aqui!"
```

### 🔹 Revelar uma mensagem

```bash
python esteganografia.py reveal imagem_codificada.png
```

---

## ⚙️ Estrutura do projeto

```
.
├── esteganografia.py
└── README.md
```

---

## 📦 Requisitos

- Python 3.x  
- Biblioteca [Pillow](https://pypi.org/project/Pillow/)

Instale o Pillow com:

```bash
pip install pillow
```

---

## 🧠 Conceitos utilizados

- Manipulação de imagens com **PIL (Pillow)**
- Conversão binária e codificação de caracteres
- Manipulação de bits (bitwise operations)
- Esteganografia digital (técnica LSB)
- Interface de linha de comando (CLI) com **argparse**

---

## ⚠️ Aviso

Esta ferramenta tem fins **educacionais e experimentais**.  
O uso para ocultar informações sigilosas deve ser feito com responsabilidade.

---

👨‍💻 **Autor:** Paulo Bajona  
🔗 [LinkedIn](https://www.linkedin.com/in/paulo-bajona)  
📧 **Contato:** bajonasantossp@gmail.com  

⭐ Se este projeto te ajudou, deixe uma estrela no repositório! ⭐
