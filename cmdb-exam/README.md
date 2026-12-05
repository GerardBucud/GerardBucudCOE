# CMDB Data Foundations practice: setup guide

This folder holds the practice page:

- `index.html`: the page (login, landing page, practice, mock exam, answer key and user profiles)
- `bank.json`: the 139 questions transcribed from the screenshots

The page works only when it is published as a Claude artifact. It needs the artifact's storage to keep the user list, the answer key edits and each person's progress. Opening `index.html` straight from your computer or hosting it on another website will show the questions, but nobody can log in.

## Publishing it from another Claude account

1. Sign in to the Claude account that should own the page, in an app where Claude can publish artifacts.
2. Attach `index.html` and `bank.json` and ask Claude:
   "Publish these two files as an artifact (index.html is the page, bank.json sits beside it), then declare these capabilities:"

```json
{
  "db": {
    "rules": [
      { "path": "", "read": "view", "write": "owner" },
      { "path": "progress", "read": "owner", "write": "owner" },
      { "path": "progress/{self}", "read": "interact", "write": "interact" },
      { "path": "claims", "read": "view", "write": "owner" },
      { "path": "claims/{self}", "read": "view", "write": "interact" }
    ]
  },
  "user": {}
}
```

3. Open the new page as the owner, log in as `gab`, and recreate your users in **User profiles**. Users, answer key edits and friends' progress belong to the old page and do not come along.

## What the rules do

- Only the page's owner can change the answer key and create users. The username `gab` works only for the owner.
- Each person can save only their own progress (`progress/{self}`) and their own login claim (`claims/{self}`).
- The owner can read everyone's progress, which feeds the scores in User profiles.

## Who can save progress

Saving needs Contributor access or higher. On a personal Claude account there is no organization, so every friend you share with is an outside viewer: the page works for them, but their progress stays in their own browser. Only people you invite as Editors can save to the page, and Editors can also change the page itself.
