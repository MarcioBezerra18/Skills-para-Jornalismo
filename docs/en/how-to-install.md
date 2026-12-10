# How to Install the Journalism & Newsroom Plugin

Step-by-step instructions for installing plugins in Claude, using this plugin's name in the examples. Based on official Anthropic documentation consulted on December 10, 2026; menus and commands may change, so check the sources at the end.

## Before You Start: Where the Plugin Comes From

A plugin reaches Claude in one of three ways: from a **marketplace** (a Git repository acting as a catalog), from **your organization** (a catalog defined by your admin), or from a **file uploaded by you**.

## Option 1: claude.ai (chat) and Cowork

1. Open **Customize** in the sidebar and select **Plugins**.
2. If the plugin is in a marketplace that isn't listed yet, use **Add > Add marketplace** and enter the repository address as `https://github.com/MarcioBezerra18/Skills-para-Jornalismo` or `MarcioBezerra18/Skills-para-Jornalismo`.
3. Find the plugin in the list and install it.
4. If you received the plugin as a `.skill` file, the same Plugins page also accepts file uploads.

## Option 2: Claude Code (terminal, VS Code, desktop app)

**Step 1: Add the marketplace**

```text
/plugin marketplace add MarcioBezerra18/Skills-para-Jornalismo
```

**Step 2: Install the plugin**

```text
/plugin install jornalismo-redacao@<marketplace-name>
```

Or directly from the terminal:

```text
claude plugin install jornalismo-redacao@<marketplace-name>
```

Use `--scope project` to limit it to a repository, or `--scope local`.

## After Installing: Confirm and Use

- **In chat or Cowork:** No command needed. Describe the task (e.g., *"This act was published in the Official Gazette, what can we get from it?"*) and the relevant skill is triggered by context.
- **In Claude Code:** Call the skill by name using `/plugin-name:skill-name`.
- **Outlet context:** The plugin reads your newsroom rules file (`contexto-do-veiculo.md`). If it still has placeholder values, the plugin asks the essentials instead of guessing.

## License and Content Origin

The plugin guides are derived from skills published under the **MIT** license by the *doubled* project (version 1.0.0), reorganized by workflow phase without altering the content.

## Sources

- Plugins in claude.ai and Cowork: https://claude.com/docs/plugins/overview
- Cowork plugins guide: https://claude.com/docs/cowork/guide/plugins
- Install plugins in Claude Code: https://code.claude.com/docs/en/plugins/install
- Help center, using plugins: https://support.claude.com/en/articles/13837440-use-plugins-in-claude
