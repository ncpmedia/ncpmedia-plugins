# NCPMEDIA for Claude Code

This repository contains the NCPMEDIA plugin and its Claude Code marketplace. The plugin connects to NCPMEDIA over HTTPS. The NCPMEDIA backend runs on the provider's servers.

## Install from GitHub

Copy the owner and repository name from the GitHub address bar, in the form `OWNER/REPOSITORY`. Substitute that value in the first command.

```bash
claude plugin marketplace add OWNER/REPOSITORY
claude plugin install ncpmedia@ncpmedia-tools
claude mcp login plugin:ncpmedia:ncpmedia --no-browser
```

Open the authorization link in a browser, check the permissions and finish the connection. When prompted over SSH, paste the complete callback address only into the terminal that started sign-in. Keep the NCPMEDIA tab open. Start a new Claude Code session.

## Try it

```text
/ncpmedia:ncpmedia Δείξε μου τα εργαλεία που έχω διαθέσιμα.
```

[Plugin guide and data flow](plugins/ncpmedia/README.md) · [Installation without GitHub](https://www.ncpmedia.com/portal/terminal.php) · [Support](https://www.ncpmedia.com/contact-us.html)
