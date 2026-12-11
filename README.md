# 🚀 Vortex SIP Softphone

![Version](https://img.shields.io/badge/version-v2.9.1-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20(x64)%20%7C%20Android-informational.svg)
![Edition](https://img.shields.io/badge/edition-FREE%20%2F%20PRO-success.svg)
![Author](https://img.shields.io/badge/desenvolvido%20por-Jean%20Palumbo%20%2F%20JPHardtec-blueviolet.svg)

**Vortex SIP Softphone** é um discador telefônico SIP corporativo de alta performance para Windows e Android, desenvolvido com motor nativo **PJSIP/PJSUA2 (C++)** e interface moderna em Dark Glassmorphism. Projetado para empresas, call centers, atendentes remotos e integradores de telefonia IP (VoIP/PABX Asterisk, FreePBX, Issabel, Elastix, 3CX, OpenSIPS, Kamailio).

---

## ⚡ Principais Recursos

- 🎧 **Qualidade de Áudio Cristalina**: Desenvolvido com motor nativo PJSIP em C++, garantindo baixíssima latência e suporte aos principais codecs VoIP (G.711 u-law/a-law, Opus, Speex).
- ⏸️ **Retenção & Retomada Perfeita (Hold / Unhold)**: Controle nativo de chamadas com re-INVITE SIP e religação imediata das portas de áudio bidirecionais (microfone e alto-falante).
- 🔄 **Reconexão Manual com 1 Clique**: Botão de reconexão (`🔄`) na barra de status. Se a internet oscilar ou o registro cair, renova o SIP `REGISTER` instantaneamente no PBX.
- 🔒 **Instância Única Inteligente (Single Instance Lock)**: Impede a abertura de múltiplas instâncias acidentais; clicar no ícone restaura e foca na janela já aberta.
- 🤝 **Transferência Cega e Assistida Focada em Ramais**: Modais de transferência simplificados que listam diretamente os ramais da empresa com busca em tempo real por nome, número ou departamento.
- 👥 **Conferência de Áudio Multi-Participantes**: Conecte até 5 ramais ou números externos simultaneamente em uma mesma chamada.
- 🔔 **Campainha Secundária (Secondary Ringtone)**: Toque simultâneo no alto-falante do computador e no headset para nunca perder uma ligação.
- 🎨 **Interface Moderna & Compacta**: Design Dark Glassmorphism elegante, largura otimizada (340px) e botão de apagar (`⌫`) perfeitamente integrado.
- 🌐 **Multi-idioma Nativo**: Suporte completo em **Português (BR)**, **English** e **Español**.
- ⏱️ **48 Horas de Teste PRO Grátis**: Qualquer nova instalação recebe 2 dias de acesso irrestrito a todos os recursos da versão **PRO**.
- 🔄 **Atualizações Automáticas Integradas**: Atualize diretamente pelo app com verificação via GitHub Releases em 1 clique.
- 🛡️ **Zero Dependências Externas (Self-Contained)**: Runtime C++ (MSVCP140, VCRUNTIME140) embutido no instalador (Application-Local Deployment). Instala e funciona direto em qualquer máquina Windows sem necessidade de instalar pacotes adicionais.

---

## 📊 Comparativo de Edições (FREE vs. PRO)

| Recurso / Funcionalidade | Edição FREE 🎁 | Edição PRO ⭐️ |
| :--- | :---: | :---: |
| **Contas SIP Ativas** | 1 Conta | Multi-Contas Ilimitadas |
| **Transferência Cega (Blind Transfer)** | ✅ Sim | ✅ Sim |
| **Transferência Assistida com Consulta** | ❌ | ✅ Sim |
| **Conferência de Áudio (Até 5 Participantes)** | ❌ | ✅ Sim |
| **Gerenciador de Ramais por Departamentos** | ❌ | ✅ Sim (Vendas, Suporte, TI, etc.) |
| **Campainha Secundária (Headset + Alto-falante)** | ❌ | ✅ Sim |
| **Histórico Detalhado & Busca de Chamadas** | ✅ Sim | ✅ Sim |
| **Atendimento Automático & Mute / Hold** | ✅ Sim | ✅ Sim |
| **Reconexão Rápida SIP** | ✅ Sim | ✅ Sim |
| **Atualizações Automáticas de Software** | Manual | ✅ Sim (Automática em 1 clique) |

---

## 📥 Download e Instalação

Baixe as versões oficiais mais recentes do **Vortex SIP**:

### 💻 Windows (10 / 11 - 64 bits)
* 📦 **[Baixar Vortex SIP v2.9.1 (Instalador Setup)](https://github.com/JPHardtec/vortex-sip/releases/download/v2.9.1/Vortex-SIP-Pro-Setup-2.9.1.exe)** *(Recomendado — inclui atalhos e auto-update)*
* 🚀 **[Baixar Vortex SIP v2.9.1 (Versão Portátil / Portable)](https://github.com/JPHardtec/vortex-sip/releases/download/v2.9.1/Vortex-SIP-Pro-2.9.1.exe)** *(Execução direta sem necessidade de instalar)*

### 📱 Android
* 📲 **[Baixar Vortex SIP Mobile (APK v2.7.9)](https://github.com/JPHardtec/vortex-sip/releases/download/v2.7.9/Vortex-SIP-Mobile-v2.7.9.apk)**

---

## 📋 Histórico Recente de Versões (Changelog)

### v2.9.1 (Atual)
* **Conferência de Áudio Real Multi-Participantes (Até 5 Pessoas)**:
  - Implementada ponte de áudio bidirecional nativa no motor PJSIP (`setConferenceCalls`), conectando todos os participantes entre si (`startTransmit` mútuo) para que todos se ouçam e falem normalmente.
  - **Card Único de Conferência**: interface unificada exibindo todos os participantes em um só cartão, com controles individuais (Espera, Mudo, Remover) e globais (Mudo Todos, Adicionar, Encerrar Tudo), sem exibir a barra de transferência assistida por engano.
  - **Seleção Múltipla & Rediscagem Rápida**: selecione vários contatos/ramais de uma vez no modal de conferência para ligar simultaneamente; se alguém não atender ou cair, o card mantém o participante com botão **🔄 Rediscar** em 1 clique.

### v2.8.9
* **Correção Crítica: Áudio de Retorno Bidirecional em Chamadas Recebidas**:
  - Corrigido problema onde a outra ponta não conseguia ouvir a voz quando ligava para o softphone.
  - O atendimento de chamadas recebidas agora força a conexão imediata do microfone e fone de ouvido à ponte de conferência de mídia do PJSIP tanto no método nativo `answer()` quanto na transição para `CONFIRMED`.
* **Desconexão Rápida & Ágil**:
  - Ciclo de monitoramento de chamadas reduzido de 10s para 3s, encerrando chamadas com sinal perdido em ~6 segundos.

### v2.8.8
* **Fix Crítico: Detecção de Desconexão Remota (BYE Perdido)**:
  - Corrigido bug onde a chamada permanecia ativa no Vortex SIP quando a outra parte desligava, porque o evento SIP DISCONNECTED não era propagado do motor nativo PJSIP para a interface.
  - Novo watchdog multi-camada: verificação de existência da chamada no motor nativo (`hasCall`), consulta do estado real da sessão SIP (`getCallInfo`), e monitoramento de pacotes RTP recebidos.
  - Se os pacotes RTP param de incrementar por 30 segundos (3 ciclos), a chamada é automaticamente encerrada — detecta desconexão mesmo quando o BYE do PBX não chega (NAT/firewall).
  - Diagnóstico aprimorado no addon C++ com logs detalhados de `onCallState` incluindo `lastReason` e `lastStatusCode`.
  - Proteção contra race condition no destrutor de `MyCall` (C++) que podia causar deadlock no mutex.
* **Novas APIs nativas**: `hasCall()` e `getCallInfo()` expostas do motor PJSIP para diagnóstico e controle avançado.

### v2.8.7
* **Design 100% SVG Corporativo (Zero Emojis)**:
  - Substituição total de todos os emojis das abas de Ramais, Contatos e Histórico por ícones vetoriais SVG de alta resolução.
  - Botões de chamada nos ramais e histórico atualizados com ícone de monofone circular verde corporativo.
  - Ações de exclusão, edição de setores, importação e exportação padronizadas com SVG minimalista e moderno.
* **Watchdog de Estado e Desconexão Remota**:
  - Implementação de monitoramento ativo de integridade da chamada conectada via estatísticas RTP nativas (`api.stats`).
  - Quando a outra parte desliga ou a sessão é encerrada pelo PBX sem emissão pontual de pacote BYE, o discador detecta a ausência da sessão no motor nativo e encerra o card imediatamente.
  - Eliminação de falsos positivos que derrubavam chamadas normais conectadas.

### v2.8.6
* **Redesign do Teclado de Ações (Estilo 3CX/Smartphone)**:
  - Botão principal circular centralizado para ligar com ícone SVG elegante e destaque visual.
  - Botões laterais estruturados em coluna com ícones em vetor e legendas dedicadas para **Capturar** e **Conf**.
  - Remoção completa de emojis e padronização da terminologia corporativa ("Puxar" substituído por "Capturar").
* **Watchdog Anti-Chamada Fantasma**:
  - Monitoramento contínuo de conectividade e atividade de mídia. Chamadas remotamente finalizadas sem evento ou presas em discagem são limpas automaticamente em segundo plano.
* **Correção de Duplicação de Contas**:
  - Deduplicação inteligente no salvamento de credenciais PBX por identificador e combinação `username + domain`.
* **Desbloqueio de Interface & Toast Notifications**:
  - Substituição de diálogos nativos bloqueantes por toasts modernos, evitando congelamento de foco no teclado e no botão de apagar.
  - Suporte ao atalho global `Esc` para liberação imediata de modais.
* **Discagem Flexível de Telefones com Formatação**:
  - Sanitização automática ao discar números contendo traços, espaços ou caracteres de formatação (ex: `4123-6530`).

### v2.8.5
* **Correção para Clientes ("Não foi possível encontrar o módulo especificado")**: Empacotamento das DLLs do Visual C++ Redistributable (MSVCP140, VCRUNTIME140) localmente na aplicação, eliminando falhas de inicialização em computadores sem o runtime C++ instalado.
* **Instância Única (Single Instance Lock)**: Evita múltiplas janelas do discador abertas ao mesmo tempo.
* **Botão de Reconexão Manual de Registro (`🔄`)**: Adicionado atalho rápido na barra de status para renovar o registro SIP imediatamente em caso de oscilação de rede.
* **Modais de Transferência Exclusivos para Ramais**: Foco direto em Ramais cadastrados nos fluxos de transferência cega e assistida, acelerando o atendimento.

### v2.8.4
* **Correção Nativa de Retomar Chamada (Hold / Unhold)**: Reescrita da retomada via re-INVITE no motor nativo PJSIP com preservação da contagem de áudio ativa (`aud_cnt=1`), garantindo o restabelecimento imediato do áudio bidirecional.
* **Ajustes de Layout**: Largura ajustada para 340px, garantindo visibilidade total do botão de apagar (`⌫`) e botões de teste de toque alinhados.

### v2.8.3
* **Estabilidade de Conferência e Logs**: Melhorias na troca de streams de conferência e logging em tempo real.

---

## 🔑 Como Ativar a Versão PRO

Para ativar a versão completa do **Vortex SIP PRO**:
1. Abra o **Vortex SIP**.
2. Clique no ícone de chave **🔑** no topo da barra de ferramentas.
3. Insira sua chave de licença no formato `VORTEX-PRO-XXXXXXXX-XXXXXXXX`.
4. Clique em **Ativar Licença**. Os recursos PRO são liberados instantaneamente!

---

## 🤝 Parceira e Distribuidora Autorizada

O **Vortex SIP** é homologado, implantado e distribuído pela **Soluciona Assessoria em T.I e Telecom**, empresa especializada em infraestrutura de redes, consultoria empresarial e soluções completas de PABX em Nuvem e Telefonia IP.

* 🌐 **Website**: [https://soluciona.inf.br](https://soluciona.inf.br)
* 💼 **Soluções Corporativas**: Telefonia IP, PABX Cloud, Troncos SIP, Consultoria e Suporte Especializado.

---

## 📄 Licença e Suporte

* **Desenvolvedor**: Jean Palumbo (JPHardtec)
* **Suporte Técnico**: Clientes atendidos pela Soluciona Assessoria em T.I e Telecom.
* **Direitos Autorais**: © 2024-2026 Jean Palumbo (JPHardtec). Todos os direitos reservados.
