# Sistema de Gestão — Gesso, Drywall, Sancas e Molduras

Sistema administrativo em Next.js + Supabase, exclusivo para o proprietário.

## Módulos

- Login administrativo
- Dashboard gerencial
- Clientes
- Obras
- Orçamentos
- Catálogo de materiais
- Catálogo de mão de obra
- Integração do catálogo aos orçamentos
- Histórico de preços
- Configurações da empresa
- Logo e banner
- Tema escuro
- RLS no Supabase
- Navegação responsiva para desktop e celular

## Administrador

E-mail autorizado no frontend/middleware:

`luanaugusto6190@gmail.com`

A senha deve ser criada no Supabase Auth e não deve ser colocada no código.

## Variáveis de ambiente

```env
NEXT_PUBLIC_SUPABASE_URL=https://SEU_PROJECT_REF.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_xxxxxxxxx
```

A primeira variável deve ser o **Project URL** do Supabase. Não use a URL do dashboard.

## Desenvolvimento

```bash
npm install
npm run dev
```

## Produção

```bash
npm run build
npm start
```

Consulte `DEPLOY-AGORA.md` para o checklist de publicação.

## Módulos finais adicionados
Fornecedores, Financeiro, Agenda, Estoque, Tarefas, Contratos, Documentos e Relatórios.
