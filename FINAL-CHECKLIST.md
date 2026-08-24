# VERSÃO FINAL — SISTEMA GESSO & DRYWALL

## Módulos
- Login exclusivo do proprietário
- Dashboard
- Clientes
- Obras
- Orçamentos
- Catálogo de materiais e mão de obra
- Histórico de preços
- Fornecedores
- Financeiro / fluxo de caixa
- Agenda e visitas
- Estoque
- Tarefas e checklists
- Contratos
- Documentos
- Relatórios com impressão/PDF pelo navegador
- Configurações da empresa: nome, logo, banner e região

## Segurança
- Supabase Auth
- Middleware restringindo áreas administrativas ao e-mail do proprietário
- RLS nas tabelas dos módulos
- Nunca colocar service_role key no frontend

## Região
Paraná (PR) como padrão comercial. Ajuste cidade/endereço nas configurações.

## Deploy
1. Configure `NEXT_PUBLIC_SUPABASE_URL` com o Project URL do Supabase.
2. Configure `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` com a Publishable key.
3. Crie/confirmar o usuário administrador no Supabase Auth.
4. Execute todas as migrations em `supabase/migrations/` na ordem.
5. `npm install`
6. `npm run build`
7. Publique o projeto.

## Observação
A atualização automática de preços de mercado deve usar uma fonte/API real e autorizada. O sistema registra preço, fonte e histórico para evitar alterações silenciosas em orçamentos antigos.
