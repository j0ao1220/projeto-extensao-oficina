# Projeto de Extensão — Landing Page ABS Center

Landing page institucional desenvolvida para a **ABS Center**, uma oficina especializada em diagnóstico automotivo, freios e sistemas ABS. O projeto foi realizado como atividade acadêmica da disciplina de **Projeto de Extensão**, com o propósito de apresentar os serviços da oficina e facilitar o contato entre a empresa e seus clientes.

## Demonstração

A aplicação está publicada na Vercel:

**[Acessar a landing page da ABS Center](https://projeto-extensao-oficina-premium.vercel.app/)**

## Objetivo do projeto

Desenvolver uma página web responsiva para fortalecer a presença digital da ABS Center, apresentar seus principais serviços e disponibilizar canais de contato para que clientes interessados possam solicitar atendimento.

## Funcionalidades

- Apresentação institucional da ABS Center.
- Exibição dos principais serviços oferecidos pela oficina.
- Informações sobre a experiência e o método de atendimento.
- Navegação entre as seções da página.
- Formulário/fluxo interativo para direcionar a solicitação de serviços.
- Atalho para contato e agendamento pelo WhatsApp.
- Layout adaptado para dispositivos móveis e computadores.

> **Escopo:** o projeto corresponde à landing page institucional. Não possui, nesta versão, banco de dados ou integração com um backend para cadastro e gerenciamento de informações.

## Tecnologias utilizadas

| Tecnologia | Utilização |
| --- | --- |
| [React](https://react.dev/) | Construção da interface |
| [TypeScript](https://www.typescriptlang.org/) | Tipagem e organização do código |
| [Vite](https://vite.dev/) | Ferramenta de desenvolvimento e build |
| [Tailwind CSS](https://tailwindcss.com/) | Estilização responsiva |
| [Lucide React](https://lucide.dev/) | Ícones da interface |
| [Vercel](https://vercel.com/) | Hospedagem e publicação |

## Executar localmente

**Pré-requisitos:** Node.js e pnpm.

1. Clone o repositório:

   ```bash
   git clone https://github.com/j0ao1220/projeto-extensao-oficina.git
   ```

2. Acesse a pasta da aplicação:

   ```bash
   cd projeto-extensao-oficina/oficina-premium
   ```

3. Instale as dependências:

   ```bash
   pnpm install
   ```

4. Inicie o servidor de desenvolvimento:

   ```bash
   pnpm dev
   ```

5. Acesse o endereço indicado no terminal (normalmente http://localhost:5173).

## Estrutura do projeto

A aplicação está organizada dentro da pasta `oficina-premium`. Os principais diretórios são:

```
projeto-extensao-oficina/
├── documentos/              # Documentos relacionados ao projeto
└── oficina-premium/
    ├── client/
    │   ├── public/           # Imagens e arquivos públicos
    │   └── src/
    │       ├── components/   # Componentes reutilizáveis
    │       ├── contexts/     # Contextos da aplicação
    │       ├── hooks/        # Hooks personalizados
    │       └── pages/        # Páginas da aplicação
    ├── package.json
    └── vite.config.ts
```

## Equipe

Projeto desenvolvido pela equipe **Kernel**:

- Yuri Santana
- Thalya Hadassa
- Marcos Amûtaria
- João Gabriel
- Ákilla
- Débora

## Repositório

[github.com/j0ao1220/projeto-extensao-oficina](https://github.com/j0ao1220/projeto-extensao-oficina)

---

Projeto acadêmico desenvolvido para a disciplina de **Projeto de Extensão**.
