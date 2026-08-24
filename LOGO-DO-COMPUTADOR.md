# Logo e banner pelo computador

A versão atual permite escolher a logo e o banner diretamente do computador.

1. Execute a migration `20260824_empresa_assets_storage.sql` no Supabase.
2. Entre no sistema como administrador.
3. Abra **Configurações**.
4. Em **Identidade visual**, clique em **Escolher logo** ou **Escolher banner**.
5. Selecione a imagem no computador.
6. Aguarde o upload.
7. Clique em **Salvar configurações**.

Os arquivos ficam no bucket `empresa-assets` do Storage do Supabase, separados pela pasta do usuário autenticado.

Limites da interface:
- Logo: 5 MB.
- Banner: 10 MB.
- Formatos: PNG, JPG, WEBP e GIF.
