# Agenda de reservas · Bar Hebling

App de reservas de mesa do Bar Hebling (Jundiaí). A gerência lança as reservas pelo celular e a equipe vê tudo atualizado na hora.

- **Tela:** `index.html` (página única, sem build).
- **Dados:** Firebase Firestore, projeto `agenda-bar-hebling`, coleção `reservas`.
- **Acesso:** dois logins internos no Firebase Authentication (e-mail/senha). O "código de acesso" digitado no app é a senha:
  - `gerencia@agenda-bar-hebling.app` – lança, edita, exclui e marca chegada.
  - `equipe@agenda-bar-hebling.app` – vê a agenda e marca chegada.
- **Regras de segurança:** `firestore.rules` (cópia do que está publicado no console do Firebase).

Para trocar um código: Firebase → Authentication → Usuários → menu do usuário → Redefinir senha (ou excluir e criar de novo com o mesmo e-mail).
