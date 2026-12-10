# Agenda de reservas · Bar Hebling

App de reservas de mesa do Bar Hebling (Jundiaí). A gerência lança as reservas pelo celular e a equipe vê tudo atualizado na hora.

- **Tela:** `index.html` (página única, sem build).
- **Dados:** Firebase Firestore, projeto `agenda-bar-hebling`. Coleção `reservas` (sem telefone) e coleção `contatos` (telefone do cliente, mesmo ID da reserva): a gerência grava, só o login da Adriana (`gerencia@`) lê. Os contatos não são apagados, para o contato pós-visita.
- **Acesso:** logins internos no Firebase Authentication (e-mail/senha). Na entrada a pessoa escolhe quem é e digita o próprio código (a senha):
  - Equipe (`equipe@agenda-bar-hebling.app`) – um código para todo o salão: consulta a agenda e marca "Cliente chegou" (não abre a ficha da reserva nem vê telefones).
  - Gerência (acesso total), um acesso por pessoa – lança, edita, exclui e marca "Cliente chegou". Cada reserva mostra quem lançou e quem alterou por último:
    - Adriana – `gerencia@agenda-bar-hebling.app`
    - Letícia – `leticia@agenda-bar-hebling.app`
  - Eder e Elizeu tiveram acesso de gerência até 06/12/2026 e agora usam o código da equipe (logins `eder@` e `elizeu@` desativados).
- **Para incluir alguém na gerência:** criar o usuário no Firebase (Authentication → Usuários), acrescentar em `USUARIOS` no `index.html` e na lista de `gerencia()` em `firestore.rules`, e publicar as regras no console do Firebase.
- **Regras de segurança:** `firestore.rules` (cópia do que está publicado no console do Firebase).

Para trocar uma senha: Firebase → Authentication → Usuários → menu (⋮) do usuário → **Excluir conta**, e depois **Adicionar usuário** com o mesmo e-mail e a senha nova. ("Redefinir senha" não serve aqui: ela manda um e-mail, e esses endereços não existem de verdade.)
