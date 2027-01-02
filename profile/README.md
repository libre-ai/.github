<!-- SPDX-FileCopyrightText: 2026 Libre AI contributors -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Libre AI

Open-source code published in this GitHub organization: one product, the kit we build with, and one small experiment.

## Product

[issue-reporting](https://github.com/libre-ai/issue-reporting) is a browser extension for describing a problem seen on a web page. It does three things, on the person’s own machine:

- it captures the visible part of a tab, or a video of a chosen source, only on request;
- it masks: the person crops, blacks out or removes what must not be handed over, then reviews the exact result;
- it exports an encrypted archive, which the person hands over themselves.

It sends nothing: there is no server, no account and no ticket. It is experimental. [Version 0.1.0](https://github.com/libre-ai/issue-reporting/releases/tag/v0.1.0) is published and none is submitted to a store: it is installed by hand in Chrome and Firefox; Safari is not qualified: it has never been tried on an Apple device. License of the code: EUPL-1.2. Its README is in French.

## Kit

[factory](https://github.com/libre-ai/factory) sits on the coding agents you already have, such as Claude Code, Codex or Pi. It gives them shared rules and skills, and creates new projects with their checks. It shows what it will write before writing it, overwrites nothing, and its removal leaves your files as they were. Tried on Linux only; the rules are in French. License: Apache-2.0.

## Experiment

[pipeau](https://github.com/libre-ai/pipeau) is a small experiment made for fun. It is not a product. It goes through the claims made in a presentation, a web page, a document or a video transcript. An AI agent reads and judges; the `pipeau verify` command, when someone runs it, checks that each quotation is present in the source, not that the claim follows from it. It needs Bun and is published neither on npm nor as a binary. License of the code: Apache-2.0. Its README is in French.

## Rules

[project-governance](https://github.com/libre-ai/project-governance) holds the shared [rules](https://github.com/libre-ai/project-governance/blob/main/RULES.md) and, also in French, the [stack](https://github.com/libre-ai/project-governance/blob/main/STACK.md) and the [strategy](https://github.com/libre-ai/project-governance/blob/main/STRATEGIE.md), with two reusable CI checks. The first checks commit sign-off, REUSE compliance and the license declared by packages. The second refuses machine-local paths and symbolic links that do not stay inside the repository.

## Contribute

Read the [contribution guide](https://github.com/libre-ai/.github/blob/main/CONTRIBUTING.md). Report a vulnerability as described in the [security policy](https://github.com/libre-ai/.github/blob/main/SECURITY.md), not in a public issue.

[Français](https://github.com/libre-ai/.github/blob/main/profile/README.fr.md)
