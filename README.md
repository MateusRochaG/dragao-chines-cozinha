# Painel da Cozinha — Dragão Chinês

Este é um site **separado** do site principal do restaurante. Ele mostra os pedidos chegando
(vindos do mesmo banco Supabase) e permite à equipe da cozinha avançar o status de cada um.

## Estrutura

```
dragao-chines-cozinha/
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── .env.example
├── .gitignore
└── src/
    ├── main.jsx
    ├── App.jsx            ← o painel em si (PIN, lista de pedidos, botões de status)
    ├── index.css
    └── supabaseClient.js
```

## Passo 1 — Conectar ao mesmo Supabase do site principal

1. Duplique `.env.example` e renomeie para `.env`.
2. Preencha com a **mesma** URL e chave pública (anon key) que você já usa no site principal:
   ```
   VITE_SUPABASE_URL=https://btpifoszlxwwhjezugne.supabase.co
   VITE_SUPABASE_ANON_KEY=sb_publishable_...
   ```
   (são os dois projetos compartilhando o mesmo banco de dados — é assim que o pedido feito no
   site do cliente aparece aqui na cozinha.)

## Passo 2 — Garantir que as tabelas de pedidos existem no Supabase

Se você ainda não rodou isso no SQL Editor do Supabase, rode agora:

```sql
create table pedidos (
  id uuid primary key default gen_random_uuid(),
  cliente_nome text,
  cliente_telefone text,
  tipo text check (tipo in ('local','viagem','entrega')),
  endereco_entrega text,
  status text default 'pendente',
  total numeric(10,2),
  criado_em timestamptz default now()
);

create table itens_pedido (
  id uuid primary key default gen_random_uuid(),
  pedido_id uuid references pedidos(id) on delete cascade,
  prato_id uuid references pratos(id),
  quantidade int default 1,
  preco_unitario numeric(10,2)
);

alter table pedidos enable row level security;
alter table itens_pedido enable row level security;

create policy "Inserir pedido" on pedidos for insert to anon with check (true);
create policy "Ler pedidos" on pedidos for select to anon using (true);
create policy "Atualizar status do pedido" on pedidos for update to anon using (true);

create policy "Inserir itens do pedido" on itens_pedido for insert to anon with check (true);
create policy "Ler itens do pedido" on itens_pedido for select to anon using (true);
```

## Passo 3 — Testar localmente (opcional)

```
npm install
npm run dev
```

Abra o link que aparecer e digite o PIN (padrão: **1234**, veja abaixo como trocar).

## Passo 4 — Trocar o PIN de entrada

Abra `src/App.jsx`, procure por:

```js
const PIN_COZINHA = "1234";
```

Troque por outro número antes de divulgar o link pra equipe.

⚠️ **Isso não é uma senha de verdade** — é só uma trava simples pra evitar que alguém abra o painel
por acidente. Qualquer pessoa que conseguir ver o código-fonte do site consegue ler esse PIN. Pra uma
proteção de verdade, o ideal é usar autenticação real (Supabase Auth) com login da equipe — posso te
ajudar a evoluir isso quando quiser.

## Passo 5 — Publicar como um site separado

1. Crie um **novo** repositório no GitHub, só para esta pasta (ex: `dragao-chines-cozinha`).
2. Use o GitHub Desktop pra subir esta pasta inteira pra esse repositório (igual você fez com o site
   principal).
3. Na Vercel ou Netlify, crie um **novo site** (não reaproveite o do cliente) apontando pra esse
   repositório.
4. Configure as mesmas variáveis de ambiente (`VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`) nas
   configurações desse novo site.
5. Depois do deploy, você terá um link só da cozinha, por exemplo:
   ```
   dragao-chines-cozinha.netlify.app
   ```
   Esse é o link que a equipe da cozinha vai deixar aberto numa tablet/computador da cozinha.

## Como funciona o painel

- Lista todos os pedidos com status diferente de "entregue" (tem uma caixinha pra mostrar os
  entregues também, se quiser revisar).
- Cada pedido mostra: número, hora, tipo (local/viagem/entrega), itens com quantidade, nome e
  telefone do cliente, endereço (se for entrega) e o total.
- Um botão avança o pedido para a próxima etapa: Recebido → Preparando → Pronto → Entregue.
- A lista se atualiza sozinha a cada 5 segundos (não precisa apertar nada, mas tem um botão
  "Atualizar" se quiser forçar).
