---
url: /api/cli/types/interfaces/interface-alter-init-sub-tasks.md
description: api documentation of AlterInitSubTasks from @tsed/cli
---

## Usage

```typescript
import { AlterInitSubTasks } from "@tsed/cli";
```

> See [/packages/cli/src/interfaces/AlterInitSubTasks.ts](https://github.com/tsedio/tsed-cli/blob/v7.10.0/packages/cli/src/interfaces/AlterInitSubTasks.ts#L0-L0).

## Overview

```ts
interface AlterInitSubTasks {
    $alterInitSubTasks(tasks: Task[], data: InitCmdContext): Task[] | Promise<Task[]>;
}
```

## $alterInitSubTasks

```ts
$alterInitSubTasks(tasks: Task[], data: InitCmdContext): Task[] | Promise<Task[]>;
```
