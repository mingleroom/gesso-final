# Publicação do sistema — checklist

## 1. Supabase

No painel do Supabase, use o **Project URL** real e a **Publishable Key** em Environment Variables.

Nunca use a URL do painel `https://supabase.com/dashboard/project/.../settings/api` como `NEXT_PUBLIC_SUPABASE_URL`.

Variáveis:

- `NEXT_PUBLIC_SUPABASE_URL=https://SEU_PROJECT_REF.supabase.co`
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_...`

## 2. Usuário administrador

Crie no Supabase Auth o usuário:

`luanaugusto6190@gmail.com`

A senha deve ser criada no próprio Supabase e nunca gravada no código.

O frontend e o middleware aceitam somente esse e-mail como administrador.

## 3. Banco

Execute as migrations da pasta `supabase/migrations` no projeto correto.

## 4. Deploy

Configure as duas variáveis acima também para o ambiente **Production** do provedor de hospedagem e faça um novo deploy.

## 5. Teste

- `/login`
- `/dashboard`
- `/clientes`
- `/obras`
- `/orcamentos`
- `/precos`
- `/historico-precos`
- `/configuracoes`

## 6. Tema

A interface final está configurada em **tema escuro** e possui navegação adaptada para desktop e celular.

## Observação

A atualização automática de preços de mercado depende de uma fonte/API definida. O sistema já possui catálogo, preço vigente e histórico; ele não inventa preços nem altera orçamentos antigos automaticamente.
