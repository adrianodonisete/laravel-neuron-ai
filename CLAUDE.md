# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working in this repository.

## Commands

- Install dependencies: `composer install`
- Run environment check: `php examples/00-check-environment.php`
- Check PHP syntax: `php -l path/to/file.php`
- Docker setup: `docker compose build`, then `docker compose run --rm php composer install`
- Run environment check in Docker: `docker compose run --rm php php examples/00-check-environment.php`
- Start MariaDB for database lessons: `docker compose up -d mariadb`
- Start optional Redis: `docker compose --profile redis up -d redis`
- Start optional containerized Ollama: `docker compose --profile ollama up -d ollama`

No project test runner or lint configuration is present. The environment check is a readiness check, not a test suite.

## Architecture

This is a plain PHP course project, not a web application or framework-based service. Composer declares PHP 8.5+, NeuronAI, and phpdotenv; Composer's PSR-4 autoloader maps `App\\` to `src/`. Runnable lesson examples live under `examples/` and load `vendor/autoload.php` directly. `src/` is currently an application-code placeholder.

`examples/00-check-environment.php` loads the project-root `.env` with phpdotenv, checks PHP/extensions and NeuronAI installation, reports whether provider keys are set without displaying values, and probes optional Ollama and MariaDB services. Later lessons may add runnable examples and classes while keeping this structure.

The optional Compose environment runs PHP CLI from `docker/php/Dockerfile`, mounts the project at `/app`, and provides MariaDB plus profile-gated Redis and Ollama. Compose overrides service hostnames for container networking; the same `.env` can be used outside Docker. Native development needs PHP 8.5+ and Composer; Docker is optional.
