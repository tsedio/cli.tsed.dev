---
url: /api/cli/types/commands/add/class-add-cmd.md
description: api documentation of AddCmd from @tsed/cli
---

## Usage

```typescript
import { AddCmd } from "@tsed/cli";
```

> See [/packages/cli/src/commands/add/AddCmd.ts](https://github.com/tsedio/tsed-cli/blob/v7.10.0/packages/cli/src/commands/add/AddCmd.ts#L0-L0).

## Overview

```ts
class AddCmd implements CommandProvider {
    protected cliPlugins: CliPlugins;
    protected packageJson: ProjectPackageJson;
    protected packageManagers: PackageManagersModule;
    $prompt(initialOptions: any): PromptQuestion[];
    $exec(ctx: AddCmdOptions): Task[];
}
```

## protected cliPlugins

```ts
protected cliPlugins: CliPlugins;
```

## protected packageJson

```ts
protected packageJson: ProjectPackageJson;
```

## protected packageManagers

```ts
protected packageManagers: PackageManagersModule;
```

## $prompt

```ts
$prompt(initialOptions: any): PromptQuestion[];
```

## $exec

```ts
$exec(ctx: AddCmdOptions): Task[];
```
