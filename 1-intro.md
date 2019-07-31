# Introduction to React

- TODO: write something about what's so great about React?
- Also TODO: Comparisons with other systems?

---

## Installation

### For OSX

1. First we need to install Homebrew, it is a package manager that we use to install other programs. Go to the Homebrew site [https://brew.sh](https://brew.sh) and copy the line of code from the Install Homebrew section.

2. Open a [[Terminal|Glossary#terminal]] window, paste the line you just copied and press `Return`. Follow the prompts to continue the installation.

3. Then install Node by running this in the terminal (*running* means copy the line below, paste it into terminal, press Return) :

```sh
brew install node
```

4. When it looks like it's done, check that node and npm installed OK by running these commands. You should see some version numbers, e.g. `v10.15.3`.
```
node -v
npm -v
```

5. Set yourself as an owner of your `~/.npm` and `/usr/local/lib/node_modules` directories by running these two commands. You'll be asked for your computer user account password:
```
sudo chown -R $(whoami) ~/.npm
sudo chown -R $(whoami) /usr/local/lib/node_modules
```

### For Windows

anyone?

---

## Create an app

We can use an npm package called `create-react-app` to create a basic React project. `Create-react-app` will make a folder with a name we give it, and download Javascript packages (including the React ones) and some template files into that folder. We will edit the template files to build our app.

Some housekeeping first, think about where you want to keep your projects on your computer. One approach is to put a "sandbox" folder somewhere - your Desktop, or user home folder. Here's how to make a sandbox folder in your home folder using the command line, and navigate there.

```
mkdir ~/sandbox
cd ~/sandbox
```

Now we are in the sandbox folder, create the app:

```
npx create-react-app my-app
```

Once it is done, change into the project folder and start the app.

```
cd my-app
yarn start
```

This launches a *hot reloading* server and shows the app in the browser. Hot reloading means we can make changes to the code and the browser will update automatically without us needing to reload.