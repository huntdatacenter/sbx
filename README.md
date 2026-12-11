# Sandbox workspace

Sandbox with AI for scratch tasks.

<details><summary>Aliases</summary>

```sh
vim ~/.zshrc  # or vim ~/.bashrc
```

Add in the end of the file:

```sh
alias opencode='cd ~/Documents/sandbox && git pull && sbx env run'
alias opencode-recreate='cd ~/Documents/sandbox && sbx env rm && git pull && sbx env run'
```

</details>

## Set API key (token)

Request new: https://ai.hpc.ntnu.no/api-key/

```sh
sbx secret set-custom --placeholder sbx-cs-AIHxY7X9LlLkTvUn --header Authorization --host llm.hpc.ntnu.no --env NTNU_API_KEY
```

## Starting the environment

```sh
sbx env run --env-arg agent=opencode  # claude
```

## Recreating the environment

```sh
sbx env rm --force --env-arg agent=opencode  # claude
sbx env run --env-arg agent=opencode  #opencode
```

Expected output:

```sh

  Enter secret:

```

Paste your token and press enter.

## Troubleshooting

In case of issues list your keys and consider to remove and add again.

```sh
sbx secret ls
```

List your sandboxes and recreate them again

```sh
sbx ls
```

```sh
sbx env rm --force --env-arg agent=opencode  # claude
```

```sh
sbx env run --env-arg agent=opencode  # claude
```

This message means that you basically have to recreate your sandbox

```txt
You may need to update environment variable NTNU_API_KEY inside existing sandboxes to "sbx-cs-AIHxY7X9LlLkTvUn" (the placeholder value).
```
