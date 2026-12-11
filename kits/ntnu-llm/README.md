# NTNU LLM access

Set your token with:

```sh
sbx secret set-custom --placeholder sbx-cs-AIHxY7X9LlLkTvUn --header Authorization --host llm.hpc.ntnu.no --env NTNU_API_KEY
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
