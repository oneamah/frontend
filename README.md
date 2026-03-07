# Frontend

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 21.1.2.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.

## CI/CD Deploy to Two EC2 Instances

This repo includes a GitHub Actions workflow at `.github/workflows/deploy-ec2.yml`.

### What it does

- Builds the Angular app on pushes to `main` (or manual `workflow_dispatch`).
- Uploads the build output as an artifact.
- Deploys the same artifact to two EC2 instances over SSH using a matrix strategy.
- Syncs to `~/deploy-staging/app` first, then publishes to Nginx web root with `sudo rsync`.
- Optionally runs one shared restart command after deploy.

### Required GitHub secrets

Create the following repository secrets:

- `EC2_HOST_1` and `EC2_HOST_2`: Public DNS or IP of each EC2 instance.
- `EC2_SSH_PRIVATE_KEY`: Private SSH key (PEM content) valid for both instances.
- `EC2_SSH_USER`: SSH user (for Amazon Linux 2 this is typically `ec2-user`).
- `EC2_SSH_PORT` (optional): SSH port. Defaults to `22` if blank.
- `EC2_DEPLOY_PATH` (optional): Absolute web root path. Defaults to `/usr/share/nginx/html` if blank.
- `EC2_RESTART_COMMAND` (optional): Post-deploy command (for example `sudo systemctl reload nginx`).

### EC2 prerequisites

- SSH access must be allowed from GitHub Actions runners (check Security Group inbound rules).
- The SSH user must be allowed to run `sudo rsync` (and optional restart command) without interactive prompts.
- `rsync` should be installed on the instance.
- Recommended: output your Terraform instance public IP/DNS values and store them as `EC2_HOST_1` and `EC2_HOST_2` secrets.
