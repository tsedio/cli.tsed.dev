---
title: CliHttpClientOptions from @tsed/cli-core
description: api documentation of CliHttpClientOptions from @tsed/cli-core
meta:
 - name: keywords
   description: api typescript node.js documentation CliHttpClientOptions interface
---
# CliHttpClientOptions - @tsed/cli-core

## Usage

```typescript
import { CliHttpClientOptions } from "@tsed/cli-core";
```

> See [/packages/cli-core/src/services/CliHttpClient.ts](https://github.com/tsedio/tsed-cli/blob/v7.10.0/packages/cli-core/src/services/CliHttpClient.ts#L0-L0).

## Overview

```ts
interface CliHttpClientOptions extends AxiosRequestConfig, Record<string, unknown> {
    qs?: Record<string, unknown>;
    withHeaders?: boolean;
}
```

<!-- Members -->

## qs

```ts
qs?: Record<string, unknown>;
```

## withHeaders

```ts
withHeaders?: boolean;
```
