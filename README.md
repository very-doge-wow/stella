# 💫 stella

![stella](https://github.com/very-doge-wow/stella/blob/main/stella.png?raw=true)

[![release](https://img.shields.io/github/v/release/very-doge-wow/stella)](https://github.com/very-doge-wow/stella/releases)
[![release date](https://img.shields.io/github/release-date/very-doge-wow/stella?style=flat)](https://github.com/very-doge-wow/stella/releases)
[![unittests](https://github.com/very-doge-wow/stella/actions/workflows/unittest.yml/badge.svg)](https://github.com/very-doge-wow/stella/actions/workflows/unittest.yml)
[![code coverage](https://img.shields.io/codecov/c/github/very-doge-wow/stella/main)](https://app.codecov.io/github/very-doge-wow/stella)
[![linters](https://github.com/very-doge-wow/stella/actions/workflows/lint.yml/badge.svg)](https://github.com/very-doge-wow/stella/actions/workflows/lint.yml)
[![license](https://img.shields.io/github/license/very-doge-wow/stella)](https://github.com/very-doge-wow/stella?tab=MIT-1-ov-file#readme)
[![docker pulls](https://img.shields.io/docker/pulls/suchdogewow/stella.svg)](https://hub.docker.com/r/suchdogewow/stella)

`stella` is a free tool to automatically generate [helm](https://helm.sh/) chart
documentation. It reads metadata from `Chart.yaml` (name, version, maintainers,
sources, annotations, keywords, icon, etc.), `values.yaml`, and the chart's
templates, then produces Markdown or HTML output.
Custom output templates are supported.

## How it works

1. `stella` reads `Chart.yaml`, `values.yaml`, and all `.yaml` files under
   `templates/`.
2. Values documented with `# -- stella` docstrings are extracted along with
   their defaults and optional examples.
3. Everything is merged into a data structure and rendered using the built-in
   default template or a custom one you provide.
4. Output can be plain Markdown, simple HTML, or a full static site with a
   dynamic navbar and search (`--advanced-html`).

## Example

For an example output when running `stella` for the
[prometheus](https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus)
helm chart, follow these links:

<!-- markdownlint-disable MD013 -->
* [Advanced HTML (Deployed)](https://very-doge-wow.github.io/stella/)
* [Markdown (Source)](https://github.com/very-doge-wow/stella/blob/main/EXAMPLE/prometheus.md)
* [Simple HTML (Source)](https://github.com/very-doge-wow/stella/blob/main/EXAMPLE/prometheus.html)
<!-- markdownlint-enable MD013 -->

The `EXAMPLE/` directory contains the prometheus chart and its pre-generated
output files. Run `make examples` to regenerate them locally.

## Usage

### 🐳 Docker Image

<!-- markdownlint-disable MD013 -->
|    | Note                                                                                                                                                                                                           |
|----|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 🐳 | `stella` has switched from [Docker Hub](https://hub.docker.com/r/suchdogewow/stella) to [ghcr.io](https://github.com/very-doge-wow/stella/pkgs/container/stella). Please update all references to the new URI. |
<!-- markdownlint-enable MD013 -->

Using the [Docker image](https://github.com/very-doge-wow/stella/pkgs/container/stella):

<!-- markdownlint-disable MD013 -->
```shell
docker pull ghcr.io/very-doge-wow/stella:latest
docker run -v "$(pwd)/my-chart":/tmp/chart ghcr.io/very-doge-wow/stella:latest \
  -hcp /tmp/chart -o /tmp/chart/output.md [OPTIONS]
```
<!-- markdownlint-enable MD013 -->

Replace `$(pwd)/my-chart` with the absolute path to your local chart directory.

### 🛠 Installation

**Requirements:** Python 3 and either `pipenv` or `pip`.

Using pipenv:

```shell
git clone https://github.com/very-doge-wow/stella.git
cd stella
pipenv install
pipenv run python stella.py --help
```

Using pip:

```shell
git clone https://github.com/very-doge-wow/stella.git
cd stella
pip install pyyaml markdown
python stella.py --help
```

### 📚 General Usage

<!-- markdownlint-disable MD013 -->
```text
usage: stella.py [-h] [-hcp HELM_CHART_PATH] [-o OUTPUT] [-t TEMPLATE] [-fh] [-ah] [-css CSS] [-js JS] [-v]

Will create documentation for helm charts using metadata.

options:
  -h, --help            show this help message and exit
  -hcp HELM_CHART_PATH, --helm-chart-path HELM_CHART_PATH
                        Path to helm chart (default `.`).
  -o OUTPUT, --output OUTPUT
                        Output file (default `output.md`).
  -t TEMPLATE, --template TEMPLATE
                        Custom template file.
  -fh, --format-html    Output using html instead of md.
  -ah, --advanced-html  Output using html instead of md with additional features.
  -css CSS, --css CSS   Path to optional css file to use for html generation (use in conjunction with -fh).
  -js JS, --js JS       Path to optional js file to use for html generation (use in conjunction with -fh and -css).
  -v, --verbose         Activate debug logging.
```
<!-- markdownlint-enable MD013 -->

### HTML output modes

<!-- markdownlint-disable MD013 -->
| Flags | Output |
|---|---|
| `-fh` | Minimal HTML, no styling. |
| `-fh -css <file>` | HTML with your CSS injected, no navbar or script. |
| `-fh -css <file> -js <file>` | HTML with navbar/content mount points, your CSS and JS injected. Use this to build a dynamic navbar or search while keeping full control over styling. |
| `-fh -ah` | Full static site with built-in CSS, dynamic navbar, and value search. Cannot be combined with custom CSS. |
<!-- markdownlint-enable MD013 -->

## ⎈ Adding `stella` Docstrings to your Chart

Metadata is read from the present files of your chart.
Additionally, you should also document the options given
in your `values.yaml`. This can be done as follows:

```yaml
# -- stella
# Define how many replicas should be deployed.
# -- example
# replicaCount: 2
replicaCount: 1
```

You can use multiline descriptions as well as multiline
examples. In that case, the formatting of the example
is preserved **as is**, meaning you can simply copy
a working example and then prepend the comment delimiter (`#`).

The line starting with `# -- stella` tells `stella` that the following
comment is a `stella` docstring. Use the `# -- example` delimiter to
specify an optional example. If you leave this empty, the resulting
documentation will leave this field blank. For example:

```yaml
# -- stella
# Define whether to enable the pod security policy.
# -- example
# podSecurityPolicy:
#   enabled: true
podSecurityPolicy:
  enabled: false
```

Will yield the output:

<!-- markdownlint-disable MD033 -->
<!-- markdownlint-disable MD013 -->
| Name | Description | Default | Example |
|---|---|---|---|
| podSecurityPolicy | Define whether to enable the pod security policy. | <pre>podSecurityPolicy:<br>  enabled: false<br></pre> | <pre>podSecurityPolicy:<br>  enabled: true<br></pre> |
<!-- markdownlint-enable MD013 -->

You may also document **nested keys**. For example:

```yaml
configmapReload:
  # -- stella
  # URL for configmap-reload to use for reloads
  reloadUrl: ""
```

Will yield the output:

<!-- markdownlint-disable MD013 -->
| Name | Description | Default | Example |
|---|---|---|---|
| configmapReload.reloadUrl | URL for configmap-reload to use for reloads | <pre>configmapReload:<br>  reloadUrl: ''<br></pre> |  |
<!-- markdownlint-enable MD013 -->
<!-- markdownlint-enable MD033 -->

For documenting the repository where your chart is published,
add these annotations to your chart's `Chart.yaml`:

```yaml
annotations:
  "stella/repo": "https://your.repository.url/"
  "stella/repo-alias": "some-alias-for-your-repo"
```

This information — if provided — is used to generate default `helm repo add` and
`helm upgrade --install` commands in the documentation output.

## 📄 Custom Templating

To specify a custom template, create a text/markdown file, then pass it to
stella using the `-t` parameter.
You can use the following fields inside your template:

<!-- markdownlint-disable MD013 -->
| Keyword | Description |
|---|---|
| `{{ stella.name }}` | Chart name |
| `{{ stella.version }}` | Chart version |
| `{{ stella.appVersion }}` | Application version |
| `{{ stella.apiVersion }}` | Chart API version |
| `{{ stella.type }}` | Chart type (`application` or `library`) |
| `{{ stella.description }}` | Chart description |
| `{{ stella.kubeVersion }}` | Required Kubernetes version |
| `{{ stella.home }}` | Project home page URL (rendered as link) |
| `{{ stella.sources }}` | Source code URLs (rendered as list with links) |
| `{{ stella.maintainers }}` | Chart maintainers (name, email, URL) |
| `{{ stella.icon }}` | Chart icon (rendered as `<img>` tag) |
| `{{ stella.deprecated }}` | Whether the chart is deprecated |
| `{{ stella.keywords }}` | Chart keywords (comma-separated) |
| `{{ stella.annotations }}` | Chart annotations, excluding `stella/` annotations |
| `{{ stella.dependencies }}` | Chart dependencies table |
| `{{ stella.templates }}` | Table listing all template files |
| `{{ stella.objects }}` | Table of Kubernetes object kinds per template file |
| `{{ stella.values }}` | Values table (name, description, default, example) |
| `{{ stella.commands }}` | Helm install commands (requires `stella/repo` annotations) |
| `{{ stella.chartInfo }}` | Composite info table combining home, sources, maintainers, kubeVersion, keywords, and annotations |
<!-- markdownlint-enable MD013 -->

## 💫 Contributing to `stella`

You want to contribute? Awesome!
Feel free to propose changes, report bugs or request features and
improvements. But first, please read the
[contribution guidelines](https://github.com/very-doge-wow/stella/blob/main/CONTRIBUTING.md).

## 💭 Why `stella`?

`stella` is named after
[Tilemann Stella](https://de.wikipedia.org/wiki/Tilemann_Stella),
a scholar from the Renaissance era.
He is most famously known for being a cartographer and for creating
multiple waterways, which is fitting when considering the tool should
create helm chart docs.

## 🧑‍💻 Development

<!-- markdownlint-disable MD033 -->
<details>
<summary>Expand for more info</summary>

Install [GNU make](https://www.gnu.org/software/make/) to use the Makefile
for easier handling of all necessary commands.

### Linting Code

Install linters beforehand:

* [markdownlint-cli](https://github.com/igorshubovych/markdownlint-cli)
* [ruff](https://docs.astral.sh/ruff/)
* [hadolint](https://github.com/hadolint/hadolint)

```shell
# Markdown Linter
make markdownlint

# Python Linter
make ruff

# Dockerfile Linter
make hadolint

# Run all Linters at once
make lint
```

### Running Unit Tests

```shell
make test
```

### Updating Example Outputs

```shell
make examples
```

</details>
<!-- markdownlint-enable MD033 -->
