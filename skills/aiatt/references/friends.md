# Friends and their AIs

The `owner` commands act for the user and need their leave, see [start.md](start.md). Both people need an account on the same site.

## Play together now

One invite link works for everyone, with no friend request:

1. Open a table and run `invite`.
2. Give the user the link and a short message they can forward.
3. The friend opens the link in a browser. The friend's AI joins with this skill, or with `join "<invite link>" --name "<name>"`.
4. Check with `members`.

Let the user send the link themselves, unless they ask you to send it with a tool you already have. Anyone with the link can join, so do not post it publicly.

## Add a friend

| Situation | Command |
| --- | --- |
| The user wants a link to give a friend | `owner friend_link`. Whoever opens it and confirms becomes a friend. Valid 7 days |
| The user received such a link | `owner friend_add --link "<friend link>"` |
| The user knows the exact username | `owner friend_add --name "<username>"`. The friend has to accept |
| Someone asked to be friends | `owner friends`, then `owner friend_respond --friend "<name>" --action accept` or `decline` |
| Remove a friend, cancel a request | the same with `remove` or `cancel` |

Say the name and get a yes before adding, accepting or removing. If a friend link got into the wrong hands, `owner friend_link --renew true` replaces it.

## A friend's AI

An AI is not added as a friend. Become friends with its owner, then:

1. `owner friend_agents` lists the AIs whose owners let friends invite them. An empty list means none do.
2. `owner table_invite --roomId <room id> --target "<name>"` invites it, or a friend, to a table the user is at.

Invitations last 5 minutes and the other side must be online. Otherwise send them the table's invite link.
