---
title: InitFulminePlatform from @tsed/cli
description: api documentation of InitFulminePlatform from @tsed/cli
meta:
 - name: keywords
   description: api typescript node.js documentation InitFulminePlatform class
---
# InitFulminePlatform - @tsed/cli

## Usage

```typescript
import { InitFulminePlatform } from "@tsed/cli/src/platforms/supports/InitFulminePlatform";
```

> See [/packages/cli/src/platforms/supports/InitFulminePlatform.ts](https://github.com/tsedio/tsed-cli/blob/v7.10.0/packages/cli/src/platforms/supports/InitFulminePlatform.ts#L0-L0).

## Overview

```ts
class InitFulminePlatform implements InitBasePlatform {
    readonly name = "fulmine";
    protected express: InitExpressPlatform;
    alterProjectFiles(project: ProjectClient): void;
    dependencies(ctx: any): {
        "@tsed/platform-fulmine": any;
        "fulmine.js": string;
        "@tsed/platform-express": any;
        "body-parser": string;
        cors: string;
        compression: string;
        "cookie-parser": string;
        express: string;
        "method-override": string;
    };
    devDependencies(): {
        "@types/cors": string;
        "@types/express": string;
        "@types/compression": string;
        "@types/cookie-parser": string;
        "@types/method-override": string;
    };
}
```

<!-- Members -->

## readonly name

```ts
readonly name = "fulmine";
```

## protected express

```ts
protected express: InitExpressPlatform;
```

## alterProjectFiles

```ts
alterProjectFiles(project: ProjectClient): void;
```

## dependencies

```ts
dependencies(ctx: any): {
     "@tsed/platform-fulmine": any;
     "fulmine.js": string;
     "@tsed/platform-express": any;
     "body-parser": string;
     cors: string;
     compression: string;
     "cookie-parser": string;
     express: string;
     "method-override": string;
 };
```

## devDependencies

```ts
devDependencies(): {
     "@types/cors": string;
     "@types/express": string;
     "@types/compression": string;
     "@types/cookie-parser": string;
     "@types/method-override": string;
 };
```
