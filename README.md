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

- **Plaquinhas:** links com identificador aleatório ou personalizado, troca de destino com histórico. Trocar o identificador de uma plaquinha já impressa mantém o antigo como apelido que continua funcionando.
- **Destinos prontos:** avaliação no Google, perfil do Instagram ou link livre. O painel monta o endereço certo a partir do que a pessoa cola.
- **Lotes:** gera várias plaquinhas de uma vez e baixa um ZIP pronto para personalizar, com cada QR code em SVG e PNG e uma planilha de códigos e endereços; depois cada uma é vinculada a um cliente e a um destino.
- **Clientes:** cadastro simples com as plaquinhas de cada um.
- **Estatísticas:** acessos por dia, celular × computador, com filtro de robôs.
- **Painel administrativo** com login por usuário e aviso quando o endereço base ainda é provisório, para não imprimir QR com endereço errado.

---

## Decisões técnicas

- **Redirecionamento 302 sem cache:** um 301 ficaria preso no cache dos leitores de QR e impediria trocar o destino.
- **Identificadores permanentes:** o banco garante que um identificador nunca volta a ser usado, para uma plaquinha impressa nunca apontar para o cliente errado.
- **Destino conferido:** só endereço https público. Rede interna, IP solto, link com senha embutida e laço para o próprio domínio são recusados, e um nome escrito com letras de outro alfabeto pede confirmação, porque pode imitar uma marca.
- **Autenticação própria:** senha com scrypt e sessão em JWT num cookie HttpOnly; a sessão é conferida no banco a cada ação, o que permite revogá-la. A tentativa de login é gravada antes de conferir a senha, com espera crescente.
- **Edição sem atropelo:** cada tela carrega a versão do registro, e salvar por cima da mudança de outra pessoa é recusado com aviso.
- **Rastro e freio:** toda escrita fica na auditoria, e existe uma pausa de emergência para as trocas de destino.
- **Privacidade de quem escaneia:** as estatísticas não guardam o navegador nem o IP da pessoa.
- **Banco protegido:** acesso só pelo servidor, tabelas com RLS e sem permissões para papéis públicos.
- **Migrações com verificação:** uma migração alterada depois de aplicada é recusada.
- **Ambiente com um comando:** um script sobe banco e aplicação no Windows, gerando os segredos locais sozinho.

Comecei com Supabase e depois migrei para um PostgreSQL simples em Docker com autenticação própria, para ter menos peças e controle total das regras.

---

## Sobre o código

O código é **privado**. Mostro a arquitetura e trechos em entrevista.

Contato: [LinkedIn](https://www.linkedin.com/in/neemiasjls/)
