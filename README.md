[README.md](https://github.com/user-attachments/files/35998739/README.md)[Uploading # MONITOR DE DISPONIBILIDADE SEFAZ

**Versão inicial**

## 1. Sobre o aplicativo

O Monitor SEFAZ acompanha a disponibilidade dos serviços da Nota Fiscal Eletrônica (NF-e) por meio do Portal Nacional da NF-e.

O aplicativo exibe três indicadores coloridos na área de notificação do Windows, próximo ao relógio:

- Autorização;
- Status serviço;
- Recepção evento.

Passe o mouse sobre cada indicador para identificar o serviço. Clique com o botão direito para abrir o monitor, atualizar a consulta, acessar o portal oficial ou encerrar o aplicativo.

A janela principal apresenta todos os serviços monitorados.

## 2. Requisitos

- Windows;
- Python 3.13;
- Conexão com a internet;
- Acesso ao Portal Nacional da NF-e.

Baixe o Python pelo site oficial: https://www.python.org/downloads/

Durante a instalação, marque a opção **Add Python to PATH**.

Utilize o Python 3.13, conforme a versão configurada no arquivo `INICIAR.bat`.

## 3. Instalação

1. Extraia os arquivos do ZIP.
2. Copie a pasta **MonitorSefaz** para o diretório Arquivos de Programas do Windows:

   ```text
   C:\Program Files\
   ```

3. Certifique-se de que o arquivo principal esteja no seguinte caminho:

   ```text
   C:\Program Files\MonitorSefaz\MonitorSefaz.py
   ```

4. Execute o arquivo `INICIAR.bat`.
5. Na primeira execução, o BAT realizará a instalação das bibliotecas necessárias.
6. Aguarde a abertura do monitor.

> **Importante:** não altere o nome ou o caminho da pasta MonitorSefaz, pois o arquivo INICIAR.bat está configurado para localizar o aplicativo nesse endereço.

O Windows poderá solicitar permissão de administrador para copiar a pasta.

## 4. Inicialização automática com o Windows

Para que o monitor seja executado automaticamente sempre que você entrar no Windows:

1. Pressione as teclas **Windows + R**.
2. Digite o comando:

   ```text
   shell:startup
   ```

3. Pressione Enter.
4. Copie o arquivo `INICIAR.bat` para a pasta de inicialização que será aberta.

Pronto! O Monitor SEFAZ será iniciado automaticamente sempre que o usuário entrar no Windows.

**Não é necessário copiar toda a pasta do aplicativo para a inicialização. Apenas o arquivo INICIAR.bat.**

### Estrutura final da instalação

```text
C:\Program Files\
└── MonitorSefaz\
    └── MonitorSefaz.py

Pasta de inicialização do Windows (shell:startup)
└── INICIAR.bat
```

Assim, o código principal permanece em uma pasta permanente e o BAT fica responsável pela inicialização automática.

## 5. Configuração e funcionamento

- O estado padrão do aplicativo é Goiás (GO).
- É possível selecionar outro estado na janela principal.
- O estado selecionado será salvo automaticamente.
- As consultas são realizadas a cada 5 minutos.
- É possível realizar uma consulta manual a qualquer momento.
- Fechar a janela apenas oculta o aplicativo.
- Para encerrar completamente, clique com o botão direito em um dos indicadores e selecione **Sair**.

## 6. Significado das cores

| Indicador | Significado |
| --- | --- |
| 🟢 Verde | Serviço disponível. |
| 🟡 Amarelo | Serviço em alerta. |
| 🔴 Vermelho | Serviço com indisponibilidade indicada pelo portal. |
| ⚪ Cinza | Serviço sem dados atuais ou não informado pelo portal. |

## 7. Exibição dos ícones no Windows

O Windows poderá ocultar os indicadores dentro da seta localizada próximo ao relógio.

Para mantê-los sempre visíveis, acesse as configurações da barra de tarefas do Windows e habilite a exibição dos ícones do Monitor SEFAZ na área de notificação.

## 8. Observações importantes

- As informações são obtidas diretamente do Portal Nacional da NF-e.
- Os dados apresentados não são necessariamente instantâneos.
- A data exibida corresponde à última verificação informada pelo portal.
- O funcionamento depende da conexão com a internet e da disponibilidade do portal oficial.
- Uma falha de comunicação com o portal não significa necessariamente que os serviços da SEFAZ estejam indisponíveis.

**Portal oficial:** https://www.nfe.fazenda.gov.br/portal/disponibilidade.aspx
README.md…]()
