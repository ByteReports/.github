# ByteReports

> Aplicativo desktop para diagnóstico de hardware Windows - simples, didático e 100% local.

[![Plataforma](https://img.shields.io/badge/Plataforma-Windows%2010%2F11-blue)](https://github.com/ByteReports)
[![Linguagem Backend](https://img.shields.io/badge/Backend-Python-yellow)](https://github.com/ByteReports)
[![Linguagem Frontend](https://img.shields.io/badge/Frontend-React-61DAFB)](https://github.com/ByteReports)
[![Status](https://img.shields.io/badge/Status-Beta-orange)](https://github.com/ByteReports)

---

## Sumário

- [Sobre o Projeto](#sobre-o-projeto)
- [Equipe](#equipe)
- [Funcionalidades](#funcionalidades)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Arquitetura](#arquitetura)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Requisitos do Sistema](#requisitos-do-sistema)
- [Execução em Desenvolvimento](#execução-em-desenvolvimento)
- [Qualidade e CI/CD](#qualidade-e-cicd)
- [Documentação do Projeto](#documentação-do-projeto)
- [Roadmap](#roadmap)

---

## Sobre o Projeto

O **ByteReports** é um aplicativo desktop para Windows que realiza varreduras e diagnósticos nos principais componentes de hardware do computador, gerando relatórios claros e acessíveis voltados para usuários com pouco conhecimento técnico.

### Problema que resolve

Com base na pesquisa realizada pela equipe, **27% dos usuários de Windows** se consideram com conhecimento avançado para realizar correções em seus próprios computadores. Os softwares de diagnóstico disponíveis no mercado são ou excessivamente técnicos ou muito limitados. O ByteReports preenche essa lacuna traduzindo dados brutos de hardware em linguagem acessível para usuários com pouco conhecimento técnico, com recomendações práticas passo a passo.

### Diferenciais

| Atributo | Ferramentas tradicionais | ByteReports |
|---|---|---|
| Formato do dado | Valores brutos e métricas técnicas | Prescrições explicativas em linguagem simples |
| Dificuldade de uso | Requer conhecimento prévio | Nível iniciante a intermediário |
| Ação sugerida | Frequentemente inexistente | Recomendações passo a passo |
| Foco do relatório | Identificação de peças | Saúde, qualidade e melhoria |
| Privacidade | Variável | 100% local, nenhum dado é enviado para a internet |

---

## Equipe

Projeto desenvolvido no **1º semestre de 2026** durante a matéria de **Projeto Integrador III** do curso de Ciência da Computação do **UniCEUB - Asa Norte**, Brasília.

| Nome | Papel | Contato |
|---|---|---|
| Luiz Felipe Santos de Abreu | Product Owner · Frontend · Backend | github.com/OGUTAO |
| Guilherme Miranda Cavalcante | Scrum Master · Frontend · Backend | github.com/M1r40107 |
| José Waldo Saraiva Câmara Neto | Documentação · Backend | github.com/josewaldoneto |
| Bruno Monteiro Fonseca | Arquitetura de software | github.com/BrunoMont18 |
| Daniel Guimarães Silva | Deploy · Organização | github.com/dadagss |


**Orientação acadêmica:**
- Professor orientador: [Tiago Leite Pereira](https://github.com/phdcaos)
- Stakeholder: Cleber Machado Ortiz

---

## Funcionalidades

### Análise de Hardware
- Varredura automática de CPU, RAM, armazenamento (HD/SSD/NVMe), rede, bateria, sistema e placa-mãe
- Coleta de métricas para atualização do painel em tempo real
- Exibição gráfica de uso atual e capacidade dos componentes
- Identificação de nome comercial das peças
- Histórico persistente em `%LOCALAPPDATA%\ByteReports\historico_downloads.json` no Windows

### Relatórios e Diagnósticos
- Classificação de severidade em três níveis com código de cores:
  - 🟢 **Saudável** - componente operando normalmente
  - 🟡 **Atenção** - situação que requer cuidado
  - 🔴 **Crítico** - problema que exige ação imediata
- Alerta automático quando HD/SSD possui menos de 10% de espaço livre
- Parecer simples e avançado para seis perfis de uso
- Resumo e sugestões por perfil de carga de trabalho
- Estimativa de risco de CPU, RAM, armazenamento e bateria
- Histórico dos relatórios exportados em PDF ou TXT
- Comparação lado a lado de dois registros históricos
- Exportação comparativa em PDF e TXT

### Acessibilidade e Educação
- Textos explicativos sobre a função de cada componente, sem jargões técnicos
- Tooltips ao passar o mouse sobre siglas como CPU, RAM e SSD
- Modos claro e escuro
- Interface com contraste acessível para pessoas com daltonismo

### Exportação
- Exportação de relatório em **PDF**
- Exportação de relatório em **TXT**
- Dois modos de relatório: **Leigo** (linguagem acessível) e **Técnico** (dados detalhados)
- O TXT é também copiado para a área de transferência, facilitando o compartilhamento por WhatsApp

### Notebooks
- Detecção automática de dispositivos portáteis
- Exibição do percentual da bateria

---

## Tecnologias Utilizadas

### Backend
- **Python** - lógica de negócio, coleta de dados e geração de relatórios
- **Flask** - API local em `127.0.0.1:5000`
- **Flask-CORS** - configuração de origem para integração com o frontend
- **psutil** - CPU, memória, discos, sistema e rede
- **WMI (Windows Management Instrumentation)** - fonte primária de dados de hardware
- **pywin32 / pythoncom** - integração COM do Windows
- **GPUtil** - dados de uso e temperatura de GPUs NVIDIA, quando disponíveis

### Frontend
- **React** - interface gráfica do usuário
- **Vite** - servidor de desenvolvimento e build de produção
- **Tailwind CSS** - estilização da interface
- **jsPDF + html2canvas** - geração de PDF
- **Lucide React** - ícones da interface
- **Vitest + Testing Library** - testes unitários e de componentes
- **ESLint** - análise estática do frontend

### Gestão e Ferramentas
- **GitHub** - controle de versão, gestão do projeto e documentação
- **Figma** - prototipação visual
- **Discord** - comunicação da equipe
- **Gemini / GitHub Copilot** - apoio ao desenvolvimento

---

## Arquitetura

O ByteReports adota uma **arquitetura em camadas** com execução 100% local na máquina do usuário.

```
┌─────────────────────────────────────────┐
│         Camada de Apresentação          │
│              (React - Frontend)         │
│  Telas: Início · Varredura · Relatório  │
└─────────────────┬───────────────────────┘
                  │ API local (HTTP)
┌─────────────────▼───────────────────────┐
│        Camada de Lógica de Negócio      │
│             (Python - Backend)          │
│ Diagnóstico · Classificação · Exportação│
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│         Camada de Coleta de Dados       │
│        (WMI - APIs nativas Windows)     │
│  CPU · RAM · Armazenamento · Bateria    │
└─────────────────────────────────────────┘
```

### Principais decisões arquiteturais

| Decisão | Justificativa |
|---|---|
| Execução 100% local | Garante privacidade total do usuário sem dependência de internet |
| Separação Frontend (React) e Backend (Python) | Permite evolução independente de cada camada |
| WMI como fonte primária | Infraestrutura nativa da Microsoft, garantindo confiabilidade |
| API local em `127.0.0.1:5000` | Mantém a comunicação restrita ao computador do usuário |
| Atualização periódica a cada 1 segundo | Mantém os indicadores de uso próximos ao painel do Windows |
| Histórico local em JSON | Evita banco externo e mantém os dados no equipamento |
| Empacotamento em executável único | Reduz barreira de instalação para usuários leigos |

### Fluxo de execução

1. Usuário inicia o frontend React e o backend Flask em ambiente de desenvolvimento, ou abre o artefato empacotado quando disponível
2. O frontend solicita `/api/hardware` ao backend local
3. Backend coleta dados por WMI, psutil e demais APIs do Windows
4. Motor de diagnóstico aplica regras de classificação, sugestões e estimativa de risco
5. Interface atualiza automaticamente os cards de hardware a cada segundo
6. Usuário gera um relatório simples ou avançado para um perfil de uso
7. Usuário exporta o relatório em PDF ou TXT
8. Exportações são armazenadas no histórico local, limitado aos 100 registros mais recentes
9. Usuário pode filtrar, visualizar, remover, limpar ou comparar registros históricos

---

## Estrutura do Projeto

```
ByteReports/repositories
├── ByteReports-backend/
│   ├── app.py                  # Inicializar backend
│   ├── bateria.py              # Módulo leitor de bateria
│   ├── cpu.py                  # Módulo leitor de cpu
│   ├── diagnostico.py          # Módulo gerador de sugestões e resumo da leitura
│   ├── disco.py                # Módulo leitor de disco
│   ├── gpu.py                  # Módulo leitor de gpu
│   ├── historico.py            # Persistência e controle do histórico local
│   ├── placa_mae.py            # Módulo leitor de placa mãe
│   ├── ram.py                  # Módulo leitor de ram
│   ├── rede.py                 # Módulo leitor de uso de rede
│   ├── relatorio_teste.json
│   ├── sistema.py              # Módulo leitor de sistema operacional
│   ├── vida_util.py            # Avaliação de risco dos componentes
│   └── utils.py
│
├── ByteReports-frontend/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── config/
│       ├── tests/
│       ├── App.css
│       ├── App.jsx
│       ├── index.css
│       └── main.jsx
│
└── ByteReports-documentos/     # Repositório que contém todos os documentos do projeto
    ├── Documentação completa - ByteReports.pdf
    ├── Plano de conversão do app em executavel.md
    ├── Plano de testes - ByteReports.pdf
    ├── Pitch Deck - ByteReports.pdf
    ├── Relatorios de sprint/
    ├── Relatórios de sprint - PI IV/
    └── Prints de tela/
```

---

## Requisitos do Sistema

| Requisito | Mínimo |
|---|---|
| Sistema Operacional | Windows 10 ou Windows 11 |
| Arquitetura | 32 bits ou 64 bits |
| Serviço WMI | Ativo (necessário para a varredura) |
| Privilégios | Execução como Administrador |
| Conexão com internet | **Não necessária**, aplicativo 100% local |
| Node.js | Node.js 22 para desenvolvimento e build do frontend |
| Python | Python 3.10 ou 3.11 recomendado pelos workflows de CI |
| Navegador | Chrome/Edge no modo de desenvolvimento; navegador ou WebView2 no modo empacotado, conforme a estratégia de distribuição |

## Execução em Desenvolvimento

### Backend

```powershell
cd ByteReports-backend
python -m pip install flask flask-cors psutil wmi GPUtil py-cpuinfo pypiwin32 pytest pytest-cov
python app.py
```

A API fica disponível em `http://127.0.0.1:5000`.

### Frontend

```powershell
cd ByteReports-frontend
npm install
npm run dev
```

O Vite encaminha as chamadas de `/api` para o backend Flask na porta 5000. A URL exibida pelo servidor Vite pode ser usada para desenvolver e testar a interface.

## Qualidade e CI/CD

O repositório possui pipelines independentes para frontend e backend.

| Pipeline | Verificações principais |
|---|---|
| Backend | Integridade e sintaxe dos módulos Python, lint de produção, Bandit, testes Linux com stubs, testes Windows com WMI real, build do `.exe`, smoke test e release |
| Frontend | ESLint, Vitest, cobertura, build Vite e integração do `dist/` com o backend para o artefato Windows |

Os workflows utilizam Python 3.10/3.11 no backend e Node.js 22 no frontend. Os detalhes operacionais estão registrados em `ByteReports-backend/DOCUMENTACAO_CI.md` e `ByteReports-frontend/DOCUMENTACAO_CI.md`.

---

## Documentação do Projeto

Os artefatos acadêmicos e de produto estão centralizados em `ByteReports-documentos/`, incluindo:

- Documentação completa do sistema
- Estrutura Analítica do Projeto
- Model Canvas
- Modelo Entidade-Relacionamento
- Pitch Deck
- Plano de conversão em executável
- Plano de testes
- Relatório comparativo de soluções de diagnóstico
- Relatório de variáveis e vida útil
- Resultados da pesquisa com usuários
- Prints das telas
- Relatórios de sprint do Projeto Integrador III e Projeto Integrador IV
- Vídeo de demonstração da versão 1.0

> **Observação de versão:** o painel possui uma indicação visual de build corporativa `v2.5.0`, enquanto os arquivos `VERSION` dos diretórios frontend e backend estão atualmente em `0.1.0`. Até a definição de uma única política de versionamento, considere `0.1.0` como versão dos artefatos/versionamento CI e `v2.5.0` como identificação visual da interface. Esta divergência é mantida explicitamente neste README até que seja corrigida no código.

---

## Roadmap

### Versão atual
- [x] Varredura de CPU, RAM e armazenamento
- [x] Varredura de rede, sistema, bateria e placa-mãe
- [x] Detecção de GPUs integradas e dedicadas
- [x] Relatório com classificação de severidade (Saudável / Atenção / Crítico)
- [x] Suporte a placas de vídeo integradas
- [x] Exportação em PDF
- [x] Exportação em TXT
- [x] Histórico local com filtros e limpeza
- [x] Comparação entre dois relatórios históricos
- [x] Estimativa simples de risco e vida útil
- [x] Parecer simples e avançado por perfil de uso
- [x] Alerta de disco com menos de 10% de espaço livre
- [x] Tooltips explicativos
- [x] Textos explicativos sobre cada componente
- [x] Modo escuro e claro
- [x] Acessibilidade para daltonismo (modo de cores alternativo)
- [x] Empacotamento em `.exe` planejado e automatizado nos workflows de CI
---

*Desenvolvido em Brasília - UniCEUB, 2026*
