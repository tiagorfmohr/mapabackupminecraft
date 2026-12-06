# Backup Minecraft

Aplicativo para Windows, feito em Python, que faz backup dos mapas (mundos) do **Minecraft Java** compactando cada um em um arquivo **ZIP** com a data no nome.

<!-- Adicione aqui uma captura de tela do app: ![Tela do Backup Minecraft](docs/screenshot.png) -->

![Imagem1]([https://github.com/user-attachments/assets/403ca6f6-2855-47b1-a9f3-8181677765d5](https://github.com/tiagorfmohr/mapabackupminecraft/blob/main/Captura%20de%20tela%202026-12-06%20175205.png))

## Funcionalidades

- Interface moderna com [customtkinter](https://github.com/TomSchimansky/CustomTkinter), com **modo escuro e claro**.
- **Pasta de origem padrão** detectada automaticamente: `%APPDATA%\.minecraft\saves`, então funciona para qualquer usuário do Windows.
- **Destino padrão** no disco secundário: o app procura o primeiro disco fixo que não seja o do sistema (por exemplo, `D:\`).
- Botões **Escolher...** para trocar a pasta de origem e a de destino.
- **Caminhos salvos** automaticamente, sem precisar escolher a cada execução.
- Lista os mapas encontrados e permite selecionar **um, vários ou todos**.
- Nome do ZIP gerado a partir do nome da pasta do mapa + data: `Meu Mapa 27-09-2026.zip`.
- Se já existir um ZIP com o mesmo nome no dia, o novo recebe um número (`Meu Mapa 27-09-2026 (2).zip`) e nada é sobrescrito.
- Compactação em segundo plano, com **barra de progresso** e **log**, sem travar a janela.
- Botão **Abrir destino** para abrir a pasta dos backups no Explorer.

## Requisitos

- Windows
- Python 3.9 ou superior (testado com Python 3.13)
- [customtkinter](https://pypi.org/project/customtkinter/)

## Como usar

```bash
python backup_minecraft.py
```

1. Confira a **pasta dos mapas** e a pasta onde os backups serão salvos. Se precisar, use **Escolher...** para alterar.
2. Marque os mapas que deseja salvar (ou use **Selecionar todos**).
3. Clique em **Fazer backup**.
4. Use **Abrir destino** para ver os arquivos ZIP gerados.

> **Dica:** feche o Minecraft antes de fazer o backup. Com o jogo aberto, alguns arquivos podem estar em uso. O app ignora esses arquivos e avisa no log, mas o ZIP pode ficar incompleto.

## Formato do backup

Cada mapa vira um ZIP com o nome da pasta e a data (`dd-mm-aaaa`):

```
D:\
├── Meu Mapa 27-09-2026.zip
└── Survival 27-09-2026.zip
```

Dentro do ZIP fica a pasta do mapa. Para restaurar, basta extrair o conteúdo dentro de `%APPDATA%\.minecraft\saves`.

## Configuração

As escolhas ficam salvas em `%APPDATA%\BackupMinecraft\config.json`:

```json
{
  "origem": "C:\\Users\\usuario\\AppData\\Roaming\\.minecraft\\saves",
  "destino": "D:\\",
  "tema": "dark"
}
```

Para voltar aos valores padrão, apague esse arquivo.

## Gerar o executável (.exe)

Para usar o app sem precisar do Python instalado:

```bash
python -m pip install pyinstaller
pyinstaller --onefile --noconsole --collect-all customtkinter backup_minecraft.py
```

O executável será criado na pasta `dist`.

## Estrutura do projeto

```
.
├── backup_minecraft.py   # aplicativo (interface + lógica de backup)
└── README.md
```

## Limitações

- Funciona somente no **Windows** (usa `ctypes.windll` para detectar discos e `os.startfile` para abrir pastas).
- Feito para o **Minecraft Java**; a pasta de saves do Bedrock é diferente.
