# Start a Hunch playbook

[Use this template](https://github.com/copyleftdev/hunch-template/generate) to create a public repository you control. Clone your new repository and [install the Hunch CLI](https://github.com/copyleftdev/hunch-cli#install-the-release). This example uses the synthetic Support Route decision from [Hunch Draft 0.2](https://github.com/copyleftdev/hunch/tree/main/0.2). Keep customer records, evidence and credentials outside the repository.

GitHub may create the repository before it copies the template. Wait until `main` contains `hunch.toml` before cloning. If you cloned an empty repository, fetch and check out `main` before editing or pushing.

## Try the example

With Hunch CLI alpha 6, run `hunch try .` from the root. The [synthetic CLI fixture](https://github.com/copyleftdev/hunch-cli/tree/v0.1.0-alpha.6/0.2/examples) routes a duplicate charge to billing but returns `["review", 1]`: confidence is 0.90, below 0.925. Replay checks recorded answers, not a live model.

Use `hunch search QUERY` to find playbooks (replace `QUERY` with a term like `support`) and `hunch try owner/repo@1.2.3` to try a published version with examples. Substitute a real repository and version; neither command sees unpublished edits.

## Author a playbook

1. Pick your own lowercase recipe ID in `recipe.json`. Set the model identifier, inputs and bindings. Edit the ordered questions in `questions.json` and review rules in `policy.json`. The current example flags ambiguous choices or confidence below 92.5%.
2. Run `hunch build . ../compiled.json` and `hunch validate ../compiled.json` with the released CLI. The output path must be new. No model or network is needed.
3. Replace this README, review the Apache-2.0 license and preserve attribution. Commit the four source files, README, license and any updated optional files described below. Push an annotated tag matching `hunch.toml`, initially `v1.0.0`. Never move a published tag. Increment the package version for a release and the recipe revision when compiled content changes.
4. Add the `hunch-playbook` topic to opt into discovery. Use an independent repository, not a fork. Direct `hunch install owner/repo@1.0.0 output.json` works without the topic. Discovery is experimental and does not guarantee inclusion.

## Add optional examples and discovery metadata

For search without a demo, keep `hunch.discovery.json`, set `examples` to 0, omit `demo` and remove `hunch.examples.json`. To opt out of both features remove both files. Neither changes the compiled recipe. Use only synthetic data: the public examples expose both the record and the evidence even if you omit the discovery topic. Limit metadata to 4096 bytes and the example array to 1–8 cases totaling at most 1 MiB. Use regular files, not links.

1. Copy an entry in `hunch.examples.json` and give it a unique lowercase slug `name`. Put invented inputs in `evidence` and copy them into `record.request.evidence`. Match the recipe's model and inputs and copy the ordered questions into the request. Supply synthetic `record.answers` keyed by question ID, using the declared options.
2. Save the `record` and `evidence` objects separately outside the repo. Run `hunch replay ../compiled.json ../record.json ../evidence.json`. Check the result against your policy and set `expected` to `[label, rule]`, where the first rule is 0 and the default follows the last rule.
3. In `hunch.discovery.json`, write a description (up to 240 characters), a category and 1–12 unique keywords. Use lowercase slugs up to 32 characters for the category and keywords. Set `examples` to the array length. After every edit, including formatting, run `sha256sum hunch.examples.json` and copy only the 64 lowercase hex digits into `demo`. Check all cases with `hunch try .`.

## Check discovery before tagging

Choose phrases a developer might type without knowing your repository name. For the starter, run:

```sh
hunch doctor . --query "billing tickets" --query "ticket routing" --strict
```

Replace those phrases when you change the playbook. Add `--repo owner/repo` to include your intended address. Doctor runs offline and prints JSON. If `missing_terms` lists a word that accurately describes your task, consider replacing a redundant keyword with it, then rerun the check. Keep at least one keyword if you use discovery metadata. `--strict` exits 1 for any missed phrase and 2 for invalid input. Run `hunch try .` separately if you bundle examples. A match predicts CLI search, not inclusion or ranking in a public registry.

## Publish

After reviewing and committing your changes on `main`, publish from your new repository:

```sh
git tag -a v1.0.0 -m 'First playbook release'
git push origin main refs/tags/v1.0.0
gh repo edit --add-topic hunch-playbook
```

The last command is optional and requires an authenticated GitHub CLI. [Refresh the index and search](https://github.com/copyleftdev/hunch-registry#readme) for your repository name. GitHub search may take time to reflect the topic. For a working example, see [Support Route](https://github.com/copyleftdev/hunch-support-route).

The four regular root files are data, not build scripts. Packaging profile 1 and the package version are independent of wire spec 0.2. Derived from the Hunch support routing example by splitting the source fields.
