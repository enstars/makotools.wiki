
# Development
<img src="https://img.shields.io/github/checks-status/enstars/makotools/development?color=8bd5ca&label=dev&logo=github&style=for-the-badge&labelColor=302D41"> <img src="https://img.shields.io/website?down_color=ed8796&down_message=offline&label=dev%20status&logo=vercel&style=for-the-badge&up_color=8aadf4&up_message=online&url=https%3A%2F%2Fstars.ensemble.moe&labelColor=302D41">

## Prerequisites
Thanks for your interest in developing MakoTools! We have a few guidelines in place for contributing in general:
- You MUST follow our [Community Guidelines](https://stars.ensemble.moe/about/guidelines)!
- Unless you have any specific circumstance where you can't join the server, every contributor MUST be a member of our Discord server. This is so we can effectively exchange ideas and talk! You can join the server [here](https://discord.gg/TVVuahrD8d)

## How to Set Up Locally
1. Install node.js and NPM. Follow the instructions [here](https://docs.npmjs.com/cli/v8/configuring-npm/install) depending on your operating system.
2. Install yarn. In the terminal, run `npm install --global yarn`.
3. Run `yarn init` to install the required packages to your repository.
4. These next few steps will vary depending on how you want to run the project. Running in **development** mode will allow you to update the project as you update the code. Meanwhile, running in **production** mode will create a build by validating the code of the project and run that build.

### Running in Production mode
1. By default, the run environment will be set to production. First, run `yarn run build` to create a build for the project. If the build process returns any errors, submit an issue.
2. Run `yarn run start` to launch the program.

### Running in Development mode
1. Since development mode is not the default for the run environment, set the environment to development.<br />
In a Unix terminal (MacOS, LinuxOS, etc.), run `export NODE_ENV=development` . <br />
In Windows Command Prompt or PowerShell, run `set NODE_ENV=development`.
1. To verify this updated `NODE_ENV`, run `echo $NODE_ENV` (Unix), or `set NODE_ENV` (Windows CMD/PowerShell). Either `development` (Unix) or `NODE_ENV=development` (Windows CMD) should be returned.
1. Create an `.env.local` file at the top level of the repo. Add a field for the Firebase private key by pasting in: `FIREBASE_PRIVATE_KEY=`
1. Ask any project admin for the private key, and paste it after the `=`. You can ask in the [Discord server](https://discord.gg/TVVuahrD8d).
1. Run `yarn run dev`. If any errors occur, please submit an issue.


## Repository Structure
The repository is currently organized by file type.
- Image files (.png, .svg, etc) are located in `/assets`
- JSON files and other data files are located in `/data`
- Stylesheets (.css, .scss) are located in `/styles`
Due to Next.js formatting requirements, .jsx files are organized based on whether they contain components or webpages. 
- Components are located in `/components` 
- Pages are located in `/pages`.

If new volunteers have any questions, message us on Discord! This README will be updated as development continues.