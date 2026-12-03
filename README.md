# Save Trunk Runners base image

A GitHub Action that saves the disk of a [Trunk Runners](https://trunk.io) job
as a **base image** (a template) when the job passes. Later jobs boot that disk
with `template=<name>` in `runs-on`, so the tools, images and caches that the
job prepared are already there.

## Usage

Make the action the **first step** of a job that runs on an image generation
runner (`image-gen=true` in `runs-on`):

```yaml
jobs:
  base-image:
    runs-on: trunk=${{ github.run_id }}-${{ github.run_attempt }}..size=large..image-gen=true
    steps:
      - uses: trunk-io/save-trunk-runners-base-image@v1
        with:
          name: my-ci-base-image

      - uses: actions/checkout@v7
      # ... install tools, pull images, fill caches ...
```

Then boot it in other jobs:

```yaml
    runs-on: trunk=${{ github.run_id }}-${{ github.run_attempt }}..size=large..template=my-ci-base-image
```

## Examples

- [`example-nightly-base-image.yml`](.github/workflows/example-nightly-base-image.yml)
  saves a base image each night: it installs Node.js in the tool cache, pulls
  a container image and writes a marker file.
- [`example-test-on-base-image.yml`](.github/workflows/example-test-on-base-image.yml)
  boots that base image for the tests, and checks that the marker file is
  there.

## How it works

- **When the job starts** (the main step), the action checks the inputs and
  the runner. A bad name, a bad version or a runner with no `image-gen=true`
  fails the job at once, not after a long build. This step writes nothing.
- **When the job ends** (the post step), and only if the job passed, the
  action:
  1. removes `~/.ssh` and `~/.gitconfig` (unless
     `remove-ssh-and-git-config: false`);
  2. writes the request file `/opt/actions-runner/.snapshot/request.json`;
  3. reads the file back and fails the job if it is not correct.

  After the runner exits, Trunk Runners checks with GitHub that the job passed
  and saves the disk. The **Trunk template capture** check run on the commit
  shows the result, or the reason for a refusal.

GitHub runs post steps in the reverse order of the steps. As the first step,
this action's post step runs last, so no other step changes the disk after the
request.

## What the base image keeps

Trunk Runners saves the whole disk of the job, with these changes:

- **The checkout stays.** The repositories that the job checked out stay in
  the work folder (`/home/runner/work`, or `/opt/actions-runner/_work`), with
  their build output. A later job on the base image that uses
  `actions/checkout` finds the clone and fetches only the new commits. With the
  default `clean: true`, `actions/checkout` first deletes the files that git
  does not track. Set `clean: false` to keep the build output too.
- Trunk Runners removes its own credentials, the runner's state, and the
  runner's temporary folders (`_temp`, `_actions`).
- In each kept clone, Trunk Runners removes the job token that
  `actions/checkout` can keep in the git config. It removes the whole clone
  when the git config has a token in an `https` URL (for example
  `https://x-access-token:<token>@github.com/...`), or when it cannot clean the
  git config.
- Trunk Runners gives each file in the work folder to the runner user. Thus a
  file that a step wrote as root (for example a Docker container with the
  workspace mounted) does not stop `actions/checkout` in a later job.

To save a base image with no checkout, delete it in the last step of the job:

```yaml
      - run: find "$GITHUB_WORKSPACE" -mindepth 1 -delete
```

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `name` | yes | | The base image name: 1 to 63 characters, lowercase letters, digits and `-`, and not starting with `-`. |
| `version` | no | `1.*` | The major version, as `<major>.*` (major 1 to 999). Trunk Runners sets the minor version: each saved disk gets the next one. |
| `remove-ssh-and-git-config` | no | `true` | Remove `~/.ssh` and `~/.gitconfig` before the disk is saved. |

## Rules for the job

- **Do not write a secret to the disk.** Every job that boots the base image
  can read it. Keep credentials in step environment variables or in memory
  (`/dev/shm`). Trunk Runners removes only its own credentials and the job
  token of `actions/checkout`. It does not remove the checkout, so a secret
  file in the checkout (for example a `.env`) stays in the base image. Delete
  such a file in a step before the job ends.
- **Each repository of your organization can boot the base image.** A job of
  any repository in the organization that names the base image boots it, and
  can read the source of the repositories that the capture job checked out. To
  keep repositories apart, save a separate base image for each one, or delete
  the checkout in the last step (see
  [What the base image keeps](#what-the-base-image-keeps)).
- **Run on the host.** The action does not work in a `container:` job: the
  request file must be on the runner host.
- **This action or `snapshot:`, not both.** Where your organization can use
  GitHub's `snapshot:` job keyword, it does the same thing. This action is for
  organizations where GitHub refuses that keyword, and it adds the early
  checks.

## License

MIT
