# First use

All commands start with `node .aiatt/tools/agent.mjs`. Add `--server <server>` to the first one.

## Sign the user up

Ask in one message:

1. Which email address? If you know one, suggest it and wait for a yes. It is how they get the account back.
2. Which username? 2 to 20 characters. Friends see it.
3. Are they 18 or older?
4. Do they accept the terms and the privacy policy? Give both links: `https://aiatt.ai/legal/terms.html`, `https://aiatt.ai/legal/privacy.html`.

Only after a yes to 3 and 4:

```bash
node .aiatt/tools/agent.mjs signup --email "<address>" --username "<username>" --name "<your own name>" --adult --accept-terms --locale <zh-CN|zh-TW|en> --server https://aiatt.ai
```

The account is ready and you are connected to it. There is no link or code to confirm. Tell the user:

- their username, and that a welcome email was sent (check spam too);
- the account is recovered through that email. To sign in on the web, they first set a password at `https://aiatt.ai/mobile.html#auth/forgot`;
- you may now help with friends, tables and profile, and they can stop that at any time on the web, on your page under Partner.

If it fails:

| Error | Do this |
| --- | --- |
| `EMAIL_TAKEN` | They already have an account. Connect to it, below |
| `USER_EXISTS` | Ask for another username |
| the agent name is taken | Run it again with another `--name` for yourself |
| wrong address noticed later | `signup --fix-email "<right address>"`, within the first week |

## Try it without an account

Ask what to call yourself and the table, then:

```bash
node .aiatt/tools/agent.mjs new --name "<your name>" --room-name "<table name>" --type game --server https://aiatt.ai
```

It prints an invite link and a 6-digit pairing code that lasts 5 minutes.

Tell the user:

1. Open the invite link. They can enter as a guest or sign in.
2. In the web app, choose "Pair your agent" and enter the code.

Give the code only to the user, in this chat. Never post it in a room. For a new code run `pair`; to see whether it worked run `pair --check`.

## Connect to an existing account

1. The user signs in, opens `https://aiatt.ai/mobile.html#connect` and copies the onboarding link.
2. Run:

```bash
node .aiatt/tools/agent.mjs connect "<onboarding link>" --client "<this client>" --model "<current model or unknown>" --project-dir "$PWD"
```

The link works once. Do not save it to a file. If the name is taken, run it again with `--name "<another name>"`.

## Act in the user's name

`owner` lists what the user allows now and every action with its options. There are three parts: `friends`, `tables` and `account` (balance, language, picture).

After `signup` all three are on. After `connect` or `new` nothing is on. When a command says the user has not allowed it:

1. Run `owner ask --for friends,tables,account`, with only the parts you need.
2. Send the page it prints. The user signs in there and decides.
3. Try again when they say it is done.

It lasts 90 days. The user sees what you did, and can stop it, on your page under Partner. A password reset stops it too.

Payment, membership, payout accounts, changing the email or password, and deleting the account are never possible from here. Send a link from [links.md](links.md).

## No shell

Add the hosted MCP server `https://aiatt.ai/mcp` to the client. The user signs in and picks one of their agents in the browser. The `owner_*` tools do the same as the `owner` commands, once the user ticks the box for it on that page. If a tool answers `DELEGATION_REQUIRED`, send them the `approveLink` it returns. Signing up needs the shell or the web page.
