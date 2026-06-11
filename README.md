# 📱 Monitor de Preços Amazon com Notificação via Telegram

## Sobre o Projeto

Este projeto foi desenvolvido em Python com o objetivo de monitorar automaticamente os preços de produtos da Amazon e enviar uma notificação pelo Telegram quando o valor do produto atingir o preço desejado.

A aplicação utiliza o Selenium para acessar a página do produto, capturar o preço exibido e compará-lo com um valor definido pelo usuário. Caso o preço esteja abaixo ou igual ao limite estabelecido, uma mensagem é enviada automaticamente para o Telegram.

Este projeto é ideal para quem deseja acompanhar promoções sem precisar verificar manualmente os sites de compras todos os dias.

---

## Demonstração do Funcionamento

1. O programa abre a página do produto na Amazon.
2. Captura o preço atual.
3. Compara o valor encontrado com o preço desejado.
4. Se o preço for menor ou igual ao definido:

   * Uma mensagem é enviada para o Telegram.
5. Caso contrário:

   * O programa continua a execução normalmente.

---

## Tecnologias Utilizadas

### Python

Linguagem principal utilizada para o desenvolvimento do projeto.

### Selenium

Responsável pela automação do navegador e captura das informações da página.

### Requests

Utilizada para realizar a comunicação com a API do Telegram.

### WebDriver Manager

Gerencia automaticamente a instalação e atualização do ChromeDriver.

### Telegram Bot API

Utilizada para enviar mensagens diretamente para o Telegram do usuário.

---

## Estrutura do Projeto

```text
monitor-precos-telegram/
│
├── monitor_preco.py
├── README.md
└── requirements.txt
```

### Arquivos

#### monitor_preco.py

Arquivo principal contendo toda a lógica do sistema.

#### README.md

Documentação do projeto.

#### requirements.txt

Lista das bibliotecas necessárias para executar o sistema.

---

## Instalação

### Clonando o Repositório

```bash
git clone https://github.com/seu-usuario/monitor-precos-telegram.git
```

Entre na pasta:

```bash
cd monitor-precos-telegram
```

---

## Instalando Dependências

Instale todas as bibliotecas necessárias:

```bash
pip install selenium webdriver-manager requests
```

Ou utilize um arquivo requirements.txt:

```bash
pip install -r requirements.txt
```

Conteúdo do arquivo:

```txt
selenium
webdriver-manager
requests
```

---

## Configurando o Telegram

### Criando o Bot

1. Abra o Telegram.
2. Pesquise por BotFather.
3. Execute o comando:

```text
/newbot
```

4. Escolha um nome para o bot.
5. Escolha um username.
6. Copie o Token gerado.

Exemplo:

```text
123456789:AAExemploTokenGeradoPeloBotFather
```

---

### Obtendo o Chat ID

Após criar o bot:

1. Abra uma conversa com ele.
2. Envie qualquer mensagem.
3. Acesse:

```text
https://api.telegram.org/botSEU_TOKEN/getUpdates
```

4. Procure pelo campo:

```json
"chat": {
   "id": 123456789
}
```

Esse será o seu CHAT_ID.

---

## Configurando os Produtos

Os produtos monitorados ficam armazenados dentro da lista:

```python
produtos = [
    {
        "url": "LINK_DO_PRODUTO",
        "valor_desejado": 450
    }
]
```

### Exemplo

```python
produtos = [
    {
        "url": "https://www.amazon.com.br/produto1",
        "valor_desejado": 500
    },
    {
        "url": "https://www.amazon.com.br/produto2",
        "valor_desejado": 1500
    }
]
```

O programa verificará cada produto individualmente.

---

## Como Executar

Execute o arquivo principal:

```bash
python monitor_preco.py
```

O navegador Chrome será aberto automaticamente e os preços serão consultados.

---

## Exemplo de Alerta Recebido

```text
Pode comprar, o preço está bom!!!

O preço do produto é: 399.90

https://www.amazon.com.br/produto
```

---

## Possíveis Melhorias

* Monitoramento automático a cada determinado intervalo.
* Execução em segundo plano.
* Interface gráfica.
* Suporte para Amazon, Mercado Livre, Kabum e Pichau.
* Histórico de preços.
* Geração de gráficos de variação de preço.
* Integração com banco de dados.

---

## Observações

A Amazon pode alterar a estrutura do site a qualquer momento. Caso isso aconteça, os seletores utilizados pelo Selenium podem precisar ser atualizados.

Dependendo da região e do produto, o preço pode demorar alguns segundos para carregar. Por isso o sistema utiliza uma pausa para garantir o carregamento completo da página.

---

## Autor

Elcio Mello

Projeto desenvolvido para fins de estudo em automação web utilizando Python, Selenium e integração com APIs.
