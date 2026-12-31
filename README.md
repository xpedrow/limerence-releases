<div align="center">
  <img src="assets/limerence-mark.svg" width="106" alt="Flor do Limerence">
  <h1>Limerence</h1>
  <p><strong>Precision. Performance. Protection.</strong></p>
  <p>Seu Windows, mais fácil de entender e cuidar.</p>
  <p><strong>Windows 10/11</strong> · x64 · PT-BR / EN · Local-first</p>
  <p>
    <a href="https://github.com/xpedrow/limerence-releases/releases/latest"><strong>⬇ Baixar versão mais recente</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/xpedrow/limerence-releases/releases">Histórico de versões</a>
    &nbsp;·&nbsp;
    <a href="#instalação">Instalação</a>
  </p>
</div>

| **Tema escuro** | **Tema claro** |
| :---: | :---: |
| <img src="assets/overview-dark.webp" alt="Visão geral do Limerence no tema escuro" width="450"> | <img src="assets/overview-light.webp" alt="Visão geral do Limerence no tema claro" width="450"> |

<sub>Capturas demonstrativas da interface v0.7.1, com dados ilustrativos; a aparência pode variar nas versões seguintes.</sub>

## Conheça o Limerence

Uma suíte desktop que reúne diagnóstico, monitoramento, segurança e manutenção em uma única interface. Criada para oferecer informações claras e ações contextualizadas, sem prometer ganhos que não foram medidos.

| Recurso | O que você pode fazer |
| --- | --- |
| **Desempenho e memória** | Acompanhar CPU, GPU, RAM, armazenamento e consumo de aplicativos. |
| **Limpeza e aplicativos** | Encontrar arquivos dispensáveis, gerenciar programas e remover componentes elegíveis. |
| **Segurança e diagnóstico** | Verificar proteções, sinais de risco, integridade e configurações do Windows. |
| **Jogos e rede** | Analisar gargalos, latência, conectividade e ajustes compatíveis com o equipamento. |
| **Manutenção e recuperação** | Diagnosticar a integridade do sistema e acessar operações de manutenção, conforme disponibilidade e requisitos. |
| **Personalização** | Escolher tema, idioma, preferências, áudio e movimento da interface. |

| **Segurança** | **Aplicativos** |
| :---: | :---: |
| <img src="assets/security-dark.webp" alt="Auditoria de proteções e achados no tema escuro" width="450"> | <img src="assets/apps-light.webp" alt="Gerenciamento de aplicativos no tema claro" width="450"> |

## Instalação

| Requisito | Compatibilidade |
| --- | --- |
| Sistema operacional | Windows 10 ou Windows 11 |
| Arquitetura | x64 (64 bits) |
| Interface | Microsoft Edge WebView2 Runtime |
| Pacote | Instalador NSIS por usuário (`.exe`) |

1. Abra a [release mais recente](https://github.com/xpedrow/limerence-releases/releases/latest).
2. Em **Assets**, baixe `Limerence_<versão>_x64-setup.exe`.
3. Se desejar, confira a integridade do instalador utilizando as informações abaixo.
4. Execute o instalador e siga as etapas exibidas.
5. Abra o Limerence.

O instalador utiliza a infraestrutura WebView2 do Windows. Não é necessário compilar o projeto nem baixar o código-fonte.

> **Importante:** use somente os instaladores deste repositório. Se houver alerta de segurança do Windows, não desative suas proteções nem ignore a advertência sem verificar a origem do arquivo.

## Atualizações

O Limerence verifica atualizações pelo GitHub, quando a opção está habilitada. Em **Configurações → Atualizações**, você também pode buscar uma nova versão manualmente.

- **Stable:** canal padrão, destinado a versões finais.
- **Development:** canal opcional de desenvolvimento, quando disponível; pode conter mudanças experimentais.

O atualizador valida a assinatura criptográfica e a versão antes da instalação, rejeita downgrades e solicita autorização para instalar. A verificação de assinatura do atualizador não equivale à assinatura Authenticode do Windows.

## Downloads e integridade

Cada versão disponibiliza:

| Arquivo | Finalidade |
| --- | --- |
| `Limerence_<versão>_x64-setup.exe` | Instalador para Windows x64. |
| `*.exe.sig` | Assinatura do pacote usada pelo atualizador. |
| `latest.json` | Manifesto de atualização. Não precisa ser aberto manualmente. |
| `SHA256SUMS.txt` | Somas SHA-256 dos artefatos. |
| `*-sbom.cdx.json` | Inventário CycloneDX de componentes de software. |

<details>
<summary><strong>Como conferir o SHA-256 do instalador</strong></summary>

Baixe o instalador e o arquivo `SHA256SUMS.txt` da mesma release. No PowerShell, na pasta onde salvou o instalador, execute (substitua o nome pelo arquivo baixado):

```powershell
Get-FileHash -Algorithm SHA256 "Limerence_0.7.3_x64-setup.exe"
```

Compare o hash exibido com o valor correspondente ao instalador em `SHA256SUMS.txt`. Se forem diferentes, **não execute o arquivo**. O hash confirma a integridade em relação à soma publicada; a autenticação criptográfica é uma verificação distinta.

</details>

## Privacidade e segurança

- Processamento local como padrão, sem telemetria automática.
- Atualizações, testes de rede e integrações opcionais podem realizar conexões externas necessárias à função.
- Operações sensíveis dependem de confirmação e da compatibilidade do computador.
- Resultados de desempenho variam conforme hardware e uso. As auditorias do Limerence não substituem um antivírus.

O Limerence está em evolução. Recursos podem variar entre versões e configurações de Windows.

## Suporte e versões

- [Versões e notas de atualização](https://github.com/xpedrow/limerence-releases/releases)
- [Reportar um problema](https://github.com/xpedrow/limerence-releases/issues/new)

Ao relatar um problema, informe a versão do Limerence, a edição e build do Windows, a etapa em que ocorreu e a mensagem de erro. Evite anexar dados pessoais, credenciais ou informações de segurança sensíveis.

---

<div align="center">
  <strong>Limerence</strong><br>
  <sub>Desenvolvido por <a href="https://github.com/xpedrow">xpedrow</a> · Repositório oficial de distribuição</sub>
</div>

