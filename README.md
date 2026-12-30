# QR Code Manager

**QR codes dinâmicos para plaquinhas de balcão, mesa e vitrine: o QR impresso nunca muda, e o destino pode ser trocado a qualquer momento pelo painel.**

Cada plaquinha recebe um link fixo, gravado no QR code (e, se quiser, num chip NFC). Quem escaneia é redirecionado para o destino configurado no painel — cardápio, Instagram, avaliação no Google — sem reimprimir nada.

> Este repositório é só a **apresentação** do projeto. O código é privado (veja o fim da página).

![Next.js](https://img.shields.io/badge/Next.js_16-App_Router-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-telas-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-Docker-4169E1?logo=postgresql&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-270_testes-6E9F18?logo=vitest&logoColor=white)

---

## Números

| | |
|---|---|
| **270** testes automáticos | mais os testes do banco, contra um PostgreSQL de verdade |
| **13** telas | painel, plaquinhas, lotes, clientes e atividade |
| **12** tabelas | PostgreSQL |
| **14** mudanças de banco versionadas | aplicadas em ordem, por script |

---

## Como funciona

```mermaid
flowchart LR
    Q["Pessoa escaneia<br/>o QR da plaquinha"] --> R["Link fixo<br/>da plaquinha"]
    R --> S["Servidor procura<br/>o destino atual"]
    S -->|"redirecionamento 302"| D["Destino escolhido<br/>(cardápio, Instagram...)"]
    S --> E["Estatística do acesso<br/>(robôs filtrados)"]
    P["Painel"] -->|"troca o destino<br/>a qualquer hora"| S
```

---

## O que faz

| Parte | Para que serve |
|---|---|
| Plaquinhas | cada uma com link fixo e destino que pode ser trocado |
| Destinos prontos | avaliação no Google, perfil do Instagram ou link livre |
| Lotes | gera várias de uma vez, com os arquivos prontos para impressão |
| Clientes | cadastro com as plaquinhas de cada um |
| Estatísticas | acessos por dia, celular e computador |

---

## Estrutura

```mermaid
flowchart LR
    V["Quem escaneia"] --> APP
    A["Dono<br/>(painel com login)"] --> APP
    APP["Next.js<br/>painel, regras e redirecionamento"] --> DB[("PostgreSQL<br/>em Docker")]
```

- **Uma aplicação só** cuida do painel e do redirecionamento.
- **Troca imediata:** o redirecionamento não fica guardado no celular de quem escaneia, então o destino novo vale na hora.
- **Link impresso é para sempre:** um código já usado nunca volta para outro cliente.
- **270 testes automatizados.**

---

## O que acontece em uma leitura

```mermaid
sequenceDiagram
    actor P as Quem escaneia
    participant A as Aplicação
    participant B as Banco de dados
    P->>A: abre o link do QR code
    A->>B: qual é o destino desta plaquinha?
    B-->>A: destino atual
    A->>A: confere se o endereço é seguro
    A-->>P: leva ao destino
    Note over A,B: só depois de responder
    A->>B: registra a leitura, sem identificar a pessoa
```

**O que esse desenho garante:** quem escaneia nunca espera a estatística ser gravada, e se ela falhar a plaquinha continua funcionando.

### A vida de uma plaquinha

```mermaid
stateDiagram-v2
    state "Sem dono" as N
    state "Ativa" as A
    state "Pausada" as P
    state "Arquivada" as X
    [*] --> N: criada sozinha ou em lote
    N --> A: ganha cliente e destino
    A --> A: troca de destino
    A --> P: pausa
    P --> A: volta
    A --> X: encerra
    P --> X: encerra
```

### Como os dados se ligam

```mermaid
erDiagram
    CLIENTE["Cliente"]
    PLAQUINHA["Plaquinha"]
    LOTE["Lote"]
    LINK_IMPRESSO["Link impresso"]
    HISTORICO_DE_DESTINO["Histórico de destino"]
    LEITURA["Leitura"]
    RESUMO_DO_DIA["Resumo do dia"]
    CLIENTE ||--o{ PLAQUINHA : tem
    LOTE ||--o{ PLAQUINHA : gera
    PLAQUINHA ||--|{ LINK_IMPRESSO : responde
    PLAQUINHA ||--o{ HISTORICO_DE_DESTINO : guarda
    PLAQUINHA ||--o{ LEITURA : recebe
    LEITURA }o--|| RESUMO_DO_DIA : soma
```

Visão simplificada: mostra as ligações, não o banco inteiro.

---

## Problemas reais e como resolvi

| Problema | Decisão | Por quê |
|---|---|---|
| O destino muda, mas a plaquinha já está impressa | O QR aponta para um link fixo, com redirecionamento temporário (302) e sem cache | Um 301 ficaria preso no leitor e impediria a troca |
| Um código antigo poderia cair em outro cliente | O banco garante que um identificador nunca é reaproveitado | A plaquinha impressa não pode mandar para o lugar errado |
| Alguém tenta usar o link para enganar quem escaneia | Só endereço público e seguro é aceito, e nome que imita marca pede confirmação | Quem escaneia confia no balcão onde a plaquinha está |
| Duas pessoas editam a mesma plaquinha | Salvar por cima da mudança do outro é recusado, com aviso | A última gravação não apaga a anterior em silêncio |
| Medir acessos sem vigiar ninguém | Robôs são filtrados e o aparelho da pessoa não é guardado | O número fica honesto e a privacidade também |

Comecei com Supabase e migrei para um PostgreSQL simples em Docker com autenticação própria: menos peças e controle total das regras.

---

## O que eu fiz

Projeto inteiro: ideia, regras, telas, banco, autenticação, redirecionamento, geração dos arquivos para impressão e testes.

---

## Sobre o código

O código é **privado**. Em entrevista, mostro o sistema funcionando, a arquitetura e trechos do código.

Contato: [LinkedIn](https://www.linkedin.com/in/neemiasjls/)
