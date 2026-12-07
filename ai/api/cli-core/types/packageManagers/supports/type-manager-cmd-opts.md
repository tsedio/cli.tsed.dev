---
title: ManagerCmdOpts from @tsed/cli-core
description: api documentation of ManagerCmdOpts from @tsed/cli-core
meta:
 - name: keywords
   description: api typescript node.js documentation ManagerCmdOpts type
---
# ManagerCmdOpts - @tsed/cli-core

## Usage

```typescript
import { ManagerCmdOpts } from "@tsed/cli-core/src/packageManagers/supports/BaseManager";
```

> See [/packages/cli-core/src/packageManagers/supports/BaseManager.ts](https://github.com/tsedio/tsed-cli/blob/v7.10.0/packages/cli-core/src/packageManagers/supports/BaseManager.ts#L0-L0).

## Overview

```ts
type ManagerCmdOpts = {
    verbose?: boolean;
} & Omit<Options, "verbose">;
```

<!-- Members -->

## verbose

```ts
verbose?: boolean;
```
