This guide offers the first steps to developing k6 extensions. By following these step-by-step instructions, you will learn how to create a functional extension under your GitHub account, run a k6 test that uses it and create a custom build of k6 using xk6..

### Prerequisites

The quick start guide assumes the reader has a GitHub account. Having a GitHub account simplifies the process of developing k6 extensions, which the guide will cover. GitHub [Codespaces](https://github.com/features/codespaces) provides a streamlined development experience for k6 extensions, reducing the need for local setup.

*If you don't have a GitHub account, please follow [Creating an account on GitHub](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github)*.

## Step by Step

### Step 1: Create a GitHub repository

Begin by creating a GitHub repository using the [grafana/xk6-example](https://github.com/grafana/xk6-example) template repository. This can be done interactively in a browser by clicking [here](https://github.com/new?template_name=xk6-example&template_owner=grafana). Name the repository `xk6-quickstart`. The repository description should be: "*Experimental k6 extension*".

Alternatively, use the [GitHub CLI](https://cli.github.com/) to create the repository.

```shell
gh repo create -p grafana/xk6-example -d "Experimental k6 extension" --public xk6-quickstart
```

Read more in [Creating a repository from a template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template).

### Step 2: Create a codespace

To create a GitHub Codespace, first go to the `xk6-quickstart` repository on GitHub created in Step 1\.

On the repository page, click the green **Code** button and then select the **Codespaces** tab from the dropdown menu.

Under the **Codespaces** tab, click the **Create new codespace** button.

GitHub will initiate the creation of a virtual development environment for the repository. The initial codespace creation may take time, but subsequent startups are faster. Once the codespace is ready, it will open in your browser as a VS Code-like environment, allowing you to begin working on your project with the repository code already checked out.

Alternatively, use the [GitHub CLI](https://cli.github.com/) to create the codespace.

```shell
gh codespace create --repo user/xk6-quickstart --web
```

Substitute `user` with your GitHub username. 

Read more in [Creating a codespace for a repository](https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository).

### Step 3: Run the example script

In the repository's root directory, you will find a file named `script.js`. When developing k6 extensions, use the `xk6 run` command instead of `k6 run` to execute your scripts.

```shell
xk6 run script.js
```

xk6 will run `script.js` without creating an executable k6 file in the current directory.

### Step 4: Build a custom k6

To use a custom k6 extension, such as `xk6-quickstart`, a custom k6 binary must be built using the `xk6 build` subcommand.

```shell
xk6 build --with github.com/user/xk6-quickstart=.
```

Substitute `user` with your GitHub username. This command builds a custom k6 executable in the current directory. It builds in the `xk6-quickstart` extension, using the current directory as the extension's source.

To execute the example k6 script, use the newly built k6 executable by running the following command.

```shell
./k6 run script.js
```

### Step 5: Experiment with it

Modify the Go source code to change the extension's functionality and try using new functionality from JavaScript.

Explore the entire source tree. You will also find smoke test, Makefile, and go test files.

## Developer Experience

While using GitHub Codespace in the browser is a simple starting point, it is worth setting up a local development environment for a better developer experience.

### Requirements

Setting up a local development environment is simple. Install [VS Code](https://code.visualstudio.com/) and its [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).

### Open the repository

Clone the `xk6-quickstart` repository, VS Code will start in the working tree:

```shell
git clone https://github.com/user/xk6-quickstart.git
code xk6-quickstart
```

Substitute `user` with your GitHub username.

VS Code will detect the [development container](https://containers.dev/) configuration and show a popup to open the project in a dev container. After you accept it, it opens the project in the dev container and rebuilds the container image if necessary.

Continue from Step 3\.

Read more in [Developing inside a Container](https://code.visualstudio.com/docs/devcontainers/containers).

## Congratulations

You have taken the first steps. You have created a `xk6-quickstart` extension under your own GitHub account. You have run k6 with this new extension, and you have also built a custom k6 with it.

You will be able to create basic extensions by modifying the source code of the `xk6-quickstart` extension.  
