# API Reference <a name="API Reference" id="api-reference"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### MiseFile <a name="MiseFile" id="mise-projen.MiseFile"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable

The `mise.toml` file for a project, and the merge point for every `Mise` mixin applied to it.

Only one `MiseFile` is allowed per project. Use `MiseFile.ensure()` to get
the existing instance or create one, and `merge()`/`addTools()` to
contribute configuration from multiple places - similar to how projen's
`TypescriptConfig` lets several components shape a single `tsconfig.json`.

#### Initializers <a name="Initializers" id="mise-projen.MiseFile.Initializer"></a>

```typescript
import { MiseFile } from 'mise-projen'

new MiseFile(scope: IConstruct, options?: MiseFileOptions)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseFile.Initializer.parameter.scope">scope</a></code> | <code>constructs.IConstruct</code> | *No description.* |
| <code><a href="#mise-projen.MiseFile.Initializer.parameter.options">options</a></code> | <code><a href="#mise-projen.MiseFileOptions">MiseFileOptions</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="mise-projen.MiseFile.Initializer.parameter.scope"></a>

- *Type:* constructs.IConstruct

---

##### `options`<sup>Optional</sup> <a name="options" id="mise-projen.MiseFile.Initializer.parameter.options"></a>

- *Type:* <a href="#mise-projen.MiseFileOptions">MiseFileOptions</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseFile.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#mise-projen.MiseFile.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#mise-projen.MiseFile.postProjectCreation">postProjectCreation</a></code> | Called once, right after `postSynthesize()`, only when the project is created for the first time. |
| <code><a href="#mise-projen.MiseFile.postSynthesize">postSynthesize</a></code> | Called after synthesis. |
| <code><a href="#mise-projen.MiseFile.preSynthesize">preSynthesize</a></code> | Called before synthesis. |
| <code><a href="#mise-projen.MiseFile.projectCreation">projectCreation</a></code> | Called once, right after `synthesize()`, only when the project is created for the first time. |
| <code><a href="#mise-projen.MiseFile.synthesize">synthesize</a></code> | Synthesizes files to the project output directory. |
| <code><a href="#mise-projen.MiseFile.addTools">addTools</a></code> | Adds (or extends) dev tools managed by mise. |
| <code><a href="#mise-projen.MiseFile.merge">merge</a></code> | Deep-merges the given configuration fragment into the current mise configuration. |

---

##### `toString` <a name="toString" id="mise-projen.MiseFile.toString"></a>

```typescript
public toString(): string
```

Returns a string representation of this construct.

##### `with` <a name="with" id="mise-projen.MiseFile.with"></a>

```typescript
public with(mixins: ...IMixin[]): IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="mise-projen.MiseFile.with.parameter.mixins"></a>

- *Type:* ...constructs.IMixin[]

The mixins to apply.

---

##### `postProjectCreation` <a name="postProjectCreation" id="mise-projen.MiseFile.postProjectCreation"></a>

```typescript
public postProjectCreation(initProject: InitProject): void
```

Called once, right after `postSynthesize()`, only when the project is created for the first time.

It does not run on later `projen` invocations. It only fires for `projen new` (or `Projects.createProject`).
It is also skipped when post-synthesis steps are disabled, e.g. `--no-post` or `PROJEN_DISABLE_POST`.
Use it for one-off setup that can be turned off by the user, like running a task to give the user immediate
feedback on their new project. Order across components is not guaranteed.

###### `initProject`<sup>Required</sup> <a name="initProject" id="mise-projen.MiseFile.postProjectCreation.parameter.initProject"></a>

- *Type:* projen.InitProject

Details about how the project was created, e.g. its type and the original CLI args.

---

##### `postSynthesize` <a name="postSynthesize" id="mise-projen.MiseFile.postSynthesize"></a>

```typescript
public postSynthesize(): void
```

Called after synthesis.

Order is *not* guaranteed.

##### `preSynthesize` <a name="preSynthesize" id="mise-projen.MiseFile.preSynthesize"></a>

```typescript
public preSynthesize(): void
```

Called before synthesis.

##### `projectCreation` <a name="projectCreation" id="mise-projen.MiseFile.projectCreation"></a>

```typescript
public projectCreation(initProject: InitProject): void
```

Called once, right after `synthesize()`, only when the project is created for the first time.

It does not run on later `projen` invocations. It only fires for `projen new` (or `Projects.createProject`).
Use it for deterministic, one-off file generation. Order across components is not guaranteed.

###### `initProject`<sup>Required</sup> <a name="initProject" id="mise-projen.MiseFile.projectCreation.parameter.initProject"></a>

- *Type:* projen.InitProject

Details about how the project was created, e.g. its type and the original CLI args.

---

##### `synthesize` <a name="synthesize" id="mise-projen.MiseFile.synthesize"></a>

```typescript
public synthesize(): void
```

Synthesizes files to the project output directory.

##### `addTools` <a name="addTools" id="mise-projen.MiseFile.addTools"></a>

```typescript
public addTools(tools: {[ key: string ]: string | string[]}): void
```

Adds (or extends) dev tools managed by mise.

*Example*

```typescript
mise.addTools({ node: '24', pnpm: ['11', '10'] });
```


###### `tools`<sup>Required</sup> <a name="tools" id="mise-projen.MiseFile.addTools.parameter.tools"></a>

- *Type:* {[ key: string ]: string | string[]}

---

##### `merge` <a name="merge" id="mise-projen.MiseFile.merge"></a>

```typescript
public merge(config: MiseTomlSchema): void
```

Deep-merges the given configuration fragment into the current mise configuration.

Objects are merged key by key, arrays are concatenated and de-duplicated, and
any other value overwrites the previous one.

###### `config`<sup>Required</sup> <a name="config" id="mise-projen.MiseFile.merge.parameter.config"></a>

- *Type:* <a href="#mise-projen.MiseTomlSchema">MiseTomlSchema</a>

---

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseFile.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#mise-projen.MiseFile.isComponent">isComponent</a></code> | Test whether the given construct is a component. |
| <code><a href="#mise-projen.MiseFile.ensure">ensure</a></code> | Returns the `MiseFile` instance attached to the given project, creating one if it doesn't already exist. |
| <code><a href="#mise-projen.MiseFile.of">of</a></code> | Returns the `MiseFile` instance already attached to the given project, if any. |

---

##### `isConstruct` <a name="isConstruct" id="mise-projen.MiseFile.isConstruct"></a>

```typescript
import { MiseFile } from 'mise-projen'

MiseFile.isConstruct(x: any)
```

Checks if `x` is a construct.

Use this method instead of `instanceof` to properly detect `Construct`
instances, even when the construct library is symlinked.

Explanation: in JavaScript, multiple copies of the `constructs` library on
disk are seen as independent, completely different libraries. As a
consequence, the class `Construct` in each copy of the `constructs` library
is seen as a different class, and an instance of one class will not test as
`instanceof` the other class. `npm install` will not create installations
like this, but users may manually symlink construct libraries together or
use a monorepo tool: in those cases, multiple copies of the `constructs`
library can be accidentally installed, and `instanceof` will behave
unpredictably. It is safest to avoid using `instanceof`, and using
this type-testing method instead.

###### `x`<sup>Required</sup> <a name="x" id="mise-projen.MiseFile.isConstruct.parameter.x"></a>

- *Type:* any

Any object.

---

##### `isComponent` <a name="isComponent" id="mise-projen.MiseFile.isComponent"></a>

```typescript
import { MiseFile } from 'mise-projen'

MiseFile.isComponent(x: any)
```

Test whether the given construct is a component.

###### `x`<sup>Required</sup> <a name="x" id="mise-projen.MiseFile.isComponent.parameter.x"></a>

- *Type:* any

---

##### `ensure` <a name="ensure" id="mise-projen.MiseFile.ensure"></a>

```typescript
import { MiseFile } from 'mise-projen'

MiseFile.ensure(scope: IConstruct, options?: MiseFileOptions)
```

Returns the `MiseFile` instance attached to the given project, creating one if it doesn't already exist.

###### `scope`<sup>Required</sup> <a name="scope" id="mise-projen.MiseFile.ensure.parameter.scope"></a>

- *Type:* constructs.IConstruct

---

###### `options`<sup>Optional</sup> <a name="options" id="mise-projen.MiseFile.ensure.parameter.options"></a>

- *Type:* <a href="#mise-projen.MiseFileOptions">MiseFileOptions</a>

---

##### `of` <a name="of" id="mise-projen.MiseFile.of"></a>

```typescript
import { MiseFile } from 'mise-projen'

MiseFile.of(scope: IConstruct)
```

Returns the `MiseFile` instance already attached to the given project, if any.

###### `scope`<sup>Required</sup> <a name="scope" id="mise-projen.MiseFile.of.parameter.scope"></a>

- *Type:* constructs.IConstruct

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseFile.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#mise-projen.MiseFile.property.project">project</a></code> | <code>projen.Project</code> | *No description.* |
| <code><a href="#mise-projen.MiseFile.property.file">file</a></code> | <code>projen.TomlFile</code> | The generated mise config file. |

---

##### `node`<sup>Required</sup> <a name="node" id="mise-projen.MiseFile.property.node"></a>

```typescript
public readonly node: Node;
```

- *Type:* constructs.Node

The tree node.

---

##### `project`<sup>Required</sup> <a name="project" id="mise-projen.MiseFile.property.project"></a>

```typescript
public readonly project: Project;
```

- *Type:* projen.Project

---

##### `file`<sup>Required</sup> <a name="file" id="mise-projen.MiseFile.property.file"></a>

```typescript
public readonly file: TomlFile;
```

- *Type:* projen.TomlFile

The generated mise config file.

---


## Structs <a name="Structs" id="Structs"></a>

### BootstrapAptSources <a name="BootstrapAptSources" id="mise-projen.BootstrapAptSources"></a>

apt source: a Launchpad PPA, or repository URIs with the key that signs them.

#### Initializer <a name="Initializer" id="mise-projen.BootstrapAptSources.Initializer"></a>

```typescript
import { BootstrapAptSources } from 'mise-projen'

const bootstrapAptSources: BootstrapAptSources = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.BootstrapAptSources.property.architectures">architectures</a></code> | <code>string</code> | architecture(s) to fetch, space-separated. |
| <code><a href="#mise-projen.BootstrapAptSources.property.components">components</a></code> | <code>string</code> | component(s), space-separated; |
| <code><a href="#mise-projen.BootstrapAptSources.property.fingerprint">fingerprint</a></code> | <code>string[]</code> | full primary key fingerprint(s) the signing key must have; |
| <code><a href="#mise-projen.BootstrapAptSources.property.key">key</a></code> | <code>string</code> | http(s) URL of the repository's signing key, armored or binary. |
| <code><a href="#mise-projen.BootstrapAptSources.property.ppa">ppa</a></code> | <code>string</code> | Launchpad PPA as owner/archive, such as git-core/ppa; |
| <code><a href="#mise-projen.BootstrapAptSources.property.state">state</a></code> | <code><a href="#mise-projen.BootstrapAptSourcesState">BootstrapAptSourcesState</a></code> | present (the default) or absent; |
| <code><a href="#mise-projen.BootstrapAptSources.property.suites">suites</a></code> | <code>string</code> | suite(s), space-separated; |
| <code><a href="#mise-projen.BootstrapAptSources.property.uris">uris</a></code> | <code>string</code> | repository URL(s), space-separated. |

---

##### `architectures`<sup>Optional</sup> <a name="architectures" id="mise-projen.BootstrapAptSources.property.architectures"></a>

```typescript
public readonly architectures: string;
```

- *Type:* string

architecture(s) to fetch, space-separated.

---

##### `components`<sup>Optional</sup> <a name="components" id="mise-projen.BootstrapAptSources.property.components"></a>

```typescript
public readonly components: string;
```

- *Type:* string

component(s), space-separated;

defaults to main, or none when suites is a path ending in /

---

##### `fingerprint`<sup>Optional</sup> <a name="fingerprint" id="mise-projen.BootstrapAptSources.property.fingerprint"></a>

```typescript
public readonly fingerprint: string[];
```

- *Type:* string[]

full primary key fingerprint(s) the signing key must have;

required with key

---

##### `key`<sup>Optional</sup> <a name="key" id="mise-projen.BootstrapAptSources.property.key"></a>

```typescript
public readonly key: string;
```

- *Type:* string

http(s) URL of the repository's signing key, armored or binary.

---

##### `ppa`<sup>Optional</sup> <a name="ppa" id="mise-projen.BootstrapAptSources.property.ppa"></a>

```typescript
public readonly ppa: string;
```

- *Type:* string

Launchpad PPA as owner/archive, such as git-core/ppa;

added on Ubuntu and Ubuntu-based releases only

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.BootstrapAptSources.property.state"></a>

```typescript
public readonly state: BootstrapAptSourcesState;
```

- *Type:* <a href="#mise-projen.BootstrapAptSourcesState">BootstrapAptSourcesState</a>

present (the default) or absent;

absent removes the source file mise wrote for this entry, and a deleted entry leaves it in place

---

##### `suites`<sup>Optional</sup> <a name="suites" id="mise-projen.BootstrapAptSources.property.suites"></a>

```typescript
public readonly suites: string;
```

- *Type:* string

suite(s), space-separated;

defaults to the release codename

---

##### `uris`<sup>Optional</sup> <a name="uris" id="mise-projen.BootstrapAptSources.property.uris"></a>

```typescript
public readonly uris: string;
```

- *Type:* string

repository URL(s), space-separated.

---

### BootstrapDnfRepos <a name="BootstrapDnfRepos" id="mise-projen.BootstrapDnfRepos"></a>

dnf repository to enable, given as a COPR project.

#### Initializer <a name="Initializer" id="mise-projen.BootstrapDnfRepos.Initializer"></a>

```typescript
import { BootstrapDnfRepos } from 'mise-projen'

const bootstrapDnfRepos: BootstrapDnfRepos = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.BootstrapDnfRepos.property.copr">copr</a></code> | <code>string</code> | COPR project as owner/project or. |

---

##### `copr`<sup>Required</sup> <a name="copr" id="mise-projen.BootstrapDnfRepos.property.copr"></a>

```typescript
public readonly copr: string;
```

- *Type:* string

COPR project as owner/project or.

---

### BootstrapHooks <a name="BootstrapHooks" id="mise-projen.BootstrapHooks"></a>

commands to run before and after bootstrap phases.

#### Initializer <a name="Initializer" id="mise-projen.BootstrapHooks.Initializer"></a>

```typescript
import { BootstrapHooks } from 'mise-projen'

const bootstrapHooks: BootstrapHooks = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.BootstrapHooks.property.final">final</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.postDefaults">postDefaults</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.postDotfiles">postDotfiles</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.postPackages">postPackages</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.postRepos">postRepos</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.postTools">postTools</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.postUser">postUser</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.preDefaults">preDefaults</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.preDotfiles">preDotfiles</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.prePackages">prePackages</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.preRepos">preRepos</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.preTools">preTools</a></code> | <code>any</code> | *No description.* |
| <code><a href="#mise-projen.BootstrapHooks.property.preUser">preUser</a></code> | <code>any</code> | *No description.* |

---

##### `final`<sup>Optional</sup> <a name="final" id="mise-projen.BootstrapHooks.property.final"></a>

```typescript
public readonly final: any;
```

- *Type:* any

---

##### `postDefaults`<sup>Optional</sup> <a name="postDefaults" id="mise-projen.BootstrapHooks.property.postDefaults"></a>

```typescript
public readonly postDefaults: any;
```

- *Type:* any

---

##### `postDotfiles`<sup>Optional</sup> <a name="postDotfiles" id="mise-projen.BootstrapHooks.property.postDotfiles"></a>

```typescript
public readonly postDotfiles: any;
```

- *Type:* any

---

##### `postPackages`<sup>Optional</sup> <a name="postPackages" id="mise-projen.BootstrapHooks.property.postPackages"></a>

```typescript
public readonly postPackages: any;
```

- *Type:* any

---

##### `postRepos`<sup>Optional</sup> <a name="postRepos" id="mise-projen.BootstrapHooks.property.postRepos"></a>

```typescript
public readonly postRepos: any;
```

- *Type:* any

---

##### `postTools`<sup>Optional</sup> <a name="postTools" id="mise-projen.BootstrapHooks.property.postTools"></a>

```typescript
public readonly postTools: any;
```

- *Type:* any

---

##### `postUser`<sup>Optional</sup> <a name="postUser" id="mise-projen.BootstrapHooks.property.postUser"></a>

```typescript
public readonly postUser: any;
```

- *Type:* any

---

##### `preDefaults`<sup>Optional</sup> <a name="preDefaults" id="mise-projen.BootstrapHooks.property.preDefaults"></a>

```typescript
public readonly preDefaults: any;
```

- *Type:* any

---

##### `preDotfiles`<sup>Optional</sup> <a name="preDotfiles" id="mise-projen.BootstrapHooks.property.preDotfiles"></a>

```typescript
public readonly preDotfiles: any;
```

- *Type:* any

---

##### `prePackages`<sup>Optional</sup> <a name="prePackages" id="mise-projen.BootstrapHooks.property.prePackages"></a>

```typescript
public readonly prePackages: any;
```

- *Type:* any

---

##### `preRepos`<sup>Optional</sup> <a name="preRepos" id="mise-projen.BootstrapHooks.property.preRepos"></a>

```typescript
public readonly preRepos: any;
```

- *Type:* any

---

##### `preTools`<sup>Optional</sup> <a name="preTools" id="mise-projen.BootstrapHooks.property.preTools"></a>

```typescript
public readonly preTools: any;
```

- *Type:* any

---

##### `preUser`<sup>Optional</sup> <a name="preUser" id="mise-projen.BootstrapHooks.property.preUser"></a>

```typescript
public readonly preUser: any;
```

- *Type:* any

---

### BootstrapMacosDock <a name="BootstrapMacosDock" id="mise-projen.BootstrapMacosDock"></a>

curated Dock preferences that compile into macOS defaults.

#### Initializer <a name="Initializer" id="mise-projen.BootstrapMacosDock.Initializer"></a>

```typescript
import { BootstrapMacosDock } from 'mise-projen'

const bootstrapMacosDock: BootstrapMacosDock = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.BootstrapMacosDock.property.apps">apps</a></code> | <code>string[]</code> | Pinned application paths in order; |
| <code><a href="#mise-projen.BootstrapMacosDock.property.autohide">autohide</a></code> | <code>boolean</code> | hide and show the Dock automatically. |
| <code><a href="#mise-projen.BootstrapMacosDock.property.autohideDelay">autohideDelay</a></code> | <code>number</code> | delay before showing the Dock. |
| <code><a href="#mise-projen.BootstrapMacosDock.property.autohideTimeModifier">autohideTimeModifier</a></code> | <code>number</code> | Dock autohide animation time modifier. |
| <code><a href="#mise-projen.BootstrapMacosDock.property.largesize">largesize</a></code> | <code>number</code> | Dock magnified icon size. |
| <code><a href="#mise-projen.BootstrapMacosDock.property.magnification">magnification</a></code> | <code>boolean</code> | enable Dock magnification. |
| <code><a href="#mise-projen.BootstrapMacosDock.property.mruSpaces">mruSpaces</a></code> | <code>boolean</code> | automatically rearrange Spaces based on most recent use. |
| <code><a href="#mise-projen.BootstrapMacosDock.property.orientation">orientation</a></code> | <code><a href="#mise-projen.BootstrapMacosDockOrientation">BootstrapMacosDockOrientation</a></code> | Dock screen edge. |
| <code><a href="#mise-projen.BootstrapMacosDock.property.showRecents">showRecents</a></code> | <code>boolean</code> | show recent applications in the Dock. |
| <code><a href="#mise-projen.BootstrapMacosDock.property.tilesize">tilesize</a></code> | <code>number</code> | Dock icon size. |

---

##### `apps`<sup>Optional</sup> <a name="apps" id="mise-projen.BootstrapMacosDock.property.apps"></a>

```typescript
public readonly apps: string[];
```

- *Type:* string[]

Pinned application paths in order;

absolute or ~/ paths ending in .app. An empty array removes application tiles.

---

##### `autohide`<sup>Optional</sup> <a name="autohide" id="mise-projen.BootstrapMacosDock.property.autohide"></a>

```typescript
public readonly autohide: boolean;
```

- *Type:* boolean

hide and show the Dock automatically.

---

##### `autohideDelay`<sup>Optional</sup> <a name="autohideDelay" id="mise-projen.BootstrapMacosDock.property.autohideDelay"></a>

```typescript
public readonly autohideDelay: number;
```

- *Type:* number

delay before showing the Dock.

---

##### `autohideTimeModifier`<sup>Optional</sup> <a name="autohideTimeModifier" id="mise-projen.BootstrapMacosDock.property.autohideTimeModifier"></a>

```typescript
public readonly autohideTimeModifier: number;
```

- *Type:* number

Dock autohide animation time modifier.

---

##### `largesize`<sup>Optional</sup> <a name="largesize" id="mise-projen.BootstrapMacosDock.property.largesize"></a>

```typescript
public readonly largesize: number;
```

- *Type:* number

Dock magnified icon size.

---

##### `magnification`<sup>Optional</sup> <a name="magnification" id="mise-projen.BootstrapMacosDock.property.magnification"></a>

```typescript
public readonly magnification: boolean;
```

- *Type:* boolean

enable Dock magnification.

---

##### `mruSpaces`<sup>Optional</sup> <a name="mruSpaces" id="mise-projen.BootstrapMacosDock.property.mruSpaces"></a>

```typescript
public readonly mruSpaces: boolean;
```

- *Type:* boolean

automatically rearrange Spaces based on most recent use.

---

##### `orientation`<sup>Optional</sup> <a name="orientation" id="mise-projen.BootstrapMacosDock.property.orientation"></a>

```typescript
public readonly orientation: BootstrapMacosDockOrientation;
```

- *Type:* <a href="#mise-projen.BootstrapMacosDockOrientation">BootstrapMacosDockOrientation</a>

Dock screen edge.

---

##### `showRecents`<sup>Optional</sup> <a name="showRecents" id="mise-projen.BootstrapMacosDock.property.showRecents"></a>

```typescript
public readonly showRecents: boolean;
```

- *Type:* boolean

show recent applications in the Dock.

---

##### `tilesize`<sup>Optional</sup> <a name="tilesize" id="mise-projen.BootstrapMacosDock.property.tilesize"></a>

```typescript
public readonly tilesize: number;
```

- *Type:* number

Dock icon size.

---

### BootstrapMacosFinder <a name="BootstrapMacosFinder" id="mise-projen.BootstrapMacosFinder"></a>

curated Finder preferences that compile into macOS defaults.

#### Initializer <a name="Initializer" id="mise-projen.BootstrapMacosFinder.Initializer"></a>

```typescript
import { BootstrapMacosFinder } from 'mise-projen'

const bootstrapMacosFinder: BootstrapMacosFinder = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.BootstrapMacosFinder.property.preferredViewStyle">preferredViewStyle</a></code> | <code><a href="#mise-projen.BootstrapMacosFinderPreferredViewStyle">BootstrapMacosFinderPreferredViewStyle</a></code> | Finder preferred view style. |
| <code><a href="#mise-projen.BootstrapMacosFinder.property.saveNewDocumentsToCloud">saveNewDocumentsToCloud</a></code> | <code>boolean</code> | save new documents to iCloud by default (applies globally to application save dialogs). |
| <code><a href="#mise-projen.BootstrapMacosFinder.property.showAllFiles">showAllFiles</a></code> | <code>boolean</code> | show hidden files in Finder. |
| <code><a href="#mise-projen.BootstrapMacosFinder.property.showExtensionsWarning">showExtensionsWarning</a></code> | <code>boolean</code> | show the warning when changing file extensions. |
| <code><a href="#mise-projen.BootstrapMacosFinder.property.showPathbar">showPathbar</a></code> | <code>boolean</code> | show the Finder path bar. |
| <code><a href="#mise-projen.BootstrapMacosFinder.property.showStatusBar">showStatusBar</a></code> | <code>boolean</code> | show the Finder status bar. |
| <code><a href="#mise-projen.BootstrapMacosFinder.property.sortFoldersFirst">sortFoldersFirst</a></code> | <code>boolean</code> | keep folders first when sorting by name. |

---

##### `preferredViewStyle`<sup>Optional</sup> <a name="preferredViewStyle" id="mise-projen.BootstrapMacosFinder.property.preferredViewStyle"></a>

```typescript
public readonly preferredViewStyle: BootstrapMacosFinderPreferredViewStyle;
```

- *Type:* <a href="#mise-projen.BootstrapMacosFinderPreferredViewStyle">BootstrapMacosFinderPreferredViewStyle</a>

Finder preferred view style.

---

##### `saveNewDocumentsToCloud`<sup>Optional</sup> <a name="saveNewDocumentsToCloud" id="mise-projen.BootstrapMacosFinder.property.saveNewDocumentsToCloud"></a>

```typescript
public readonly saveNewDocumentsToCloud: boolean;
```

- *Type:* boolean

save new documents to iCloud by default (applies globally to application save dialogs).

---

##### `showAllFiles`<sup>Optional</sup> <a name="showAllFiles" id="mise-projen.BootstrapMacosFinder.property.showAllFiles"></a>

```typescript
public readonly showAllFiles: boolean;
```

- *Type:* boolean

show hidden files in Finder.

---

##### `showExtensionsWarning`<sup>Optional</sup> <a name="showExtensionsWarning" id="mise-projen.BootstrapMacosFinder.property.showExtensionsWarning"></a>

```typescript
public readonly showExtensionsWarning: boolean;
```

- *Type:* boolean

show the warning when changing file extensions.

---

##### `showPathbar`<sup>Optional</sup> <a name="showPathbar" id="mise-projen.BootstrapMacosFinder.property.showPathbar"></a>

```typescript
public readonly showPathbar: boolean;
```

- *Type:* boolean

show the Finder path bar.

---

##### `showStatusBar`<sup>Optional</sup> <a name="showStatusBar" id="mise-projen.BootstrapMacosFinder.property.showStatusBar"></a>

```typescript
public readonly showStatusBar: boolean;
```

- *Type:* boolean

show the Finder status bar.

---

##### `sortFoldersFirst`<sup>Optional</sup> <a name="sortFoldersFirst" id="mise-projen.BootstrapMacosFinder.property.sortFoldersFirst"></a>

```typescript
public readonly sortFoldersFirst: boolean;
```

- *Type:* boolean

keep folders first when sorting by name.

---

### BootstrapMacosKeyboard <a name="BootstrapMacosKeyboard" id="mise-projen.BootstrapMacosKeyboard"></a>

curated keyboard preferences that compile into macOS defaults.

#### Initializer <a name="Initializer" id="mise-projen.BootstrapMacosKeyboard.Initializer"></a>

```typescript
import { BootstrapMacosKeyboard } from 'mise-projen'

const bootstrapMacosKeyboard: BootstrapMacosKeyboard = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.BootstrapMacosKeyboard.property.automaticCapitalization">automaticCapitalization</a></code> | <code>boolean</code> | automatically capitalize words. |
| <code><a href="#mise-projen.BootstrapMacosKeyboard.property.automaticSpellingCorrection">automaticSpellingCorrection</a></code> | <code>boolean</code> | automatically correct spelling. |
| <code><a href="#mise-projen.BootstrapMacosKeyboard.property.fnState">fnState</a></code> | <code>boolean</code> | use F1, F2, etc. |
| <code><a href="#mise-projen.BootstrapMacosKeyboard.property.initialKeyRepeat">initialKeyRepeat</a></code> | <code>number</code> | delay before key repeat starts. |
| <code><a href="#mise-projen.BootstrapMacosKeyboard.property.keyRepeat">keyRepeat</a></code> | <code>number</code> | keyboard repeat interval. |
| <code><a href="#mise-projen.BootstrapMacosKeyboard.property.pressAndHold">pressAndHold</a></code> | <code>boolean</code> | enable press-and-hold accent picker. |

---

##### `automaticCapitalization`<sup>Optional</sup> <a name="automaticCapitalization" id="mise-projen.BootstrapMacosKeyboard.property.automaticCapitalization"></a>

```typescript
public readonly automaticCapitalization: boolean;
```

- *Type:* boolean

automatically capitalize words.

---

##### `automaticSpellingCorrection`<sup>Optional</sup> <a name="automaticSpellingCorrection" id="mise-projen.BootstrapMacosKeyboard.property.automaticSpellingCorrection"></a>

```typescript
public readonly automaticSpellingCorrection: boolean;
```

- *Type:* boolean

automatically correct spelling.

---

##### `fnState`<sup>Optional</sup> <a name="fnState" id="mise-projen.BootstrapMacosKeyboard.property.fnState"></a>

```typescript
public readonly fnState: boolean;
```

- *Type:* boolean

use F1, F2, etc.

as standard function keys

---

##### `initialKeyRepeat`<sup>Optional</sup> <a name="initialKeyRepeat" id="mise-projen.BootstrapMacosKeyboard.property.initialKeyRepeat"></a>

```typescript
public readonly initialKeyRepeat: number;
```

- *Type:* number

delay before key repeat starts.

---

##### `keyRepeat`<sup>Optional</sup> <a name="keyRepeat" id="mise-projen.BootstrapMacosKeyboard.property.keyRepeat"></a>

```typescript
public readonly keyRepeat: number;
```

- *Type:* number

keyboard repeat interval.

---

##### `pressAndHold`<sup>Optional</sup> <a name="pressAndHold" id="mise-projen.BootstrapMacosKeyboard.property.pressAndHold"></a>

```typescript
public readonly pressAndHold: boolean;
```

- *Type:* boolean

enable press-and-hold accent picker.

---

### BootstrapMacosTrackpad <a name="BootstrapMacosTrackpad" id="mise-projen.BootstrapMacosTrackpad"></a>

curated trackpad preferences that compile into macOS defaults.

#### Initializer <a name="Initializer" id="mise-projen.BootstrapMacosTrackpad.Initializer"></a>

```typescript
import { BootstrapMacosTrackpad } from 'mise-projen'

const bootstrapMacosTrackpad: BootstrapMacosTrackpad = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.BootstrapMacosTrackpad.property.tapToClick">tapToClick</a></code> | <code>boolean</code> | enable tap to click for built-in and Bluetooth trackpads. |
| <code><a href="#mise-projen.BootstrapMacosTrackpad.property.threeFingerDrag">threeFingerDrag</a></code> | <code>boolean</code> | enable three finger drag for built-in and Bluetooth trackpads. |

---

##### `tapToClick`<sup>Optional</sup> <a name="tapToClick" id="mise-projen.BootstrapMacosTrackpad.property.tapToClick"></a>

```typescript
public readonly tapToClick: boolean;
```

- *Type:* boolean

enable tap to click for built-in and Bluetooth trackpads.

---

##### `threeFingerDrag`<sup>Optional</sup> <a name="threeFingerDrag" id="mise-projen.BootstrapMacosTrackpad.property.threeFingerDrag"></a>

```typescript
public readonly threeFingerDrag: boolean;
```

- *Type:* boolean

enable three finger drag for built-in and Bluetooth trackpads.

---

### BootstrapMiseShellActivate <a name="BootstrapMiseShellActivate" id="mise-projen.BootstrapMiseShellActivate"></a>

declarative mise shell activation snippets, applied with `mise bootstrap mise-shell-activate apply`.

#### Initializer <a name="Initializer" id="mise-projen.BootstrapMiseShellActivate.Initializer"></a>

```typescript
import { BootstrapMiseShellActivate } from 'mise-projen'

const bootstrapMiseShellActivate: BootstrapMiseShellActivate = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.BootstrapMiseShellActivate.property.bash">bash</a></code> | <code>any</code> | manage the activation blocks in ~/.bash_profile (shims) and ~/.bashrc (activate); a mode applies to both files. |
| <code><a href="#mise-projen.BootstrapMiseShellActivate.property.bashProfile">bashProfile</a></code> | <code>any</code> | manage the activation block in ~/.bash_profile; shims by default. |
| <code><a href="#mise-projen.BootstrapMiseShellActivate.property.bashrc">bashrc</a></code> | <code>any</code> | manage the activation block in ~/.bashrc; activate by default. |
| <code><a href="#mise-projen.BootstrapMiseShellActivate.property.fish">fish</a></code> | <code>any</code> | manage the activation block in ~/.config/fish/config.fish; activate by default, and auto activates interactive shells and uses shims otherwise. |
| <code><a href="#mise-projen.BootstrapMiseShellActivate.property.zprofile">zprofile</a></code> | <code>any</code> | manage the activation block in ~/.zprofile; shims by default. |
| <code><a href="#mise-projen.BootstrapMiseShellActivate.property.zsh">zsh</a></code> | <code>any</code> | manage the activation blocks in ~/.zprofile (shims) and ~/.zshrc (activate); a mode applies to both files, and ~/.zshenv is never written. |
| <code><a href="#mise-projen.BootstrapMiseShellActivate.property.zshenv">zshenv</a></code> | <code>any</code> | manage the activation block in ~/.zshenv, which zsh reads for every script; shims by default. |
| <code><a href="#mise-projen.BootstrapMiseShellActivate.property.zshrc">zshrc</a></code> | <code>any</code> | manage the activation block in ~/.zshrc; activate by default. |

---

##### `bash`<sup>Optional</sup> <a name="bash" id="mise-projen.BootstrapMiseShellActivate.property.bash"></a>

```typescript
public readonly bash: any;
```

- *Type:* any

manage the activation blocks in ~/.bash_profile (shims) and ~/.bashrc (activate); a mode applies to both files.

---

##### `bashProfile`<sup>Optional</sup> <a name="bashProfile" id="mise-projen.BootstrapMiseShellActivate.property.bashProfile"></a>

```typescript
public readonly bashProfile: any;
```

- *Type:* any

manage the activation block in ~/.bash_profile; shims by default.

---

##### `bashrc`<sup>Optional</sup> <a name="bashrc" id="mise-projen.BootstrapMiseShellActivate.property.bashrc"></a>

```typescript
public readonly bashrc: any;
```

- *Type:* any

manage the activation block in ~/.bashrc; activate by default.

---

##### `fish`<sup>Optional</sup> <a name="fish" id="mise-projen.BootstrapMiseShellActivate.property.fish"></a>

```typescript
public readonly fish: any;
```

- *Type:* any

manage the activation block in ~/.config/fish/config.fish; activate by default, and auto activates interactive shells and uses shims otherwise.

---

##### `zprofile`<sup>Optional</sup> <a name="zprofile" id="mise-projen.BootstrapMiseShellActivate.property.zprofile"></a>

```typescript
public readonly zprofile: any;
```

- *Type:* any

manage the activation block in ~/.zprofile; shims by default.

---

##### `zsh`<sup>Optional</sup> <a name="zsh" id="mise-projen.BootstrapMiseShellActivate.property.zsh"></a>

```typescript
public readonly zsh: any;
```

- *Type:* any

manage the activation blocks in ~/.zprofile (shims) and ~/.zshrc (activate); a mode applies to both files, and ~/.zshenv is never written.

---

##### `zshenv`<sup>Optional</sup> <a name="zshenv" id="mise-projen.BootstrapMiseShellActivate.property.zshenv"></a>

```typescript
public readonly zshenv: any;
```

- *Type:* any

manage the activation block in ~/.zshenv, which zsh reads for every script; shims by default.

---

##### `zshrc`<sup>Optional</sup> <a name="zshrc" id="mise-projen.BootstrapMiseShellActivate.property.zshrc"></a>

```typescript
public readonly zshrc: any;
```

- *Type:* any

manage the activation block in ~/.zshrc; activate by default.

---

### DepsProvider <a name="DepsProvider" id="mise-projen.DepsProvider"></a>

Prepare provider configuration.

#### Initializer <a name="Initializer" id="mise-projen.DepsProvider.Initializer"></a>

```typescript
import { DepsProvider } from 'mise-projen'

const depsProvider: DepsProvider = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.DepsProvider.property.auto">auto</a></code> | <code>boolean</code> | Auto-run before `mise x` and `mise run`. |
| <code><a href="#mise-projen.DepsProvider.property.depends">depends</a></code> | <code>string[]</code> | Other deps providers that must complete before this one runs. |
| <code><a href="#mise-projen.DepsProvider.property.description">description</a></code> | <code>string</code> | Description shown in output. |
| <code><a href="#mise-projen.DepsProvider.property.dir">dir</a></code> | <code>string</code> | Working directory for the command. |
| <code><a href="#mise-projen.DepsProvider.property.env">env</a></code> | <code>{[ key: string ]: string}</code> | Environment variables to set. |
| <code><a href="#mise-projen.DepsProvider.property.outputs">outputs</a></code> | <code>string[]</code> | Files/directories that should be newer than sources. |
| <code><a href="#mise-projen.DepsProvider.property.run">run</a></code> | <code>string</code> | Command to run when stale. |
| <code><a href="#mise-projen.DepsProvider.property.skipIf">skipIf</a></code> | <code>string</code> | Shell command that decides whether the provider is fresh: if it exits 0, `run` is skipped; |
| <code><a href="#mise-projen.DepsProvider.property.sources">sources</a></code> | <code>string[]</code> | Files/patterns to check for changes. |
| <code><a href="#mise-projen.DepsProvider.property.timeout">timeout</a></code> | <code>string</code> | Timeout for the run command (e.g., "30s", "5m", "1h"). |
| <code><a href="#mise-projen.DepsProvider.property.upgrade">upgrade</a></code> | <code>any</code> | Optional provider for mise deps upgrade, independent of installation. |

---

##### `auto`<sup>Optional</sup> <a name="auto" id="mise-projen.DepsProvider.property.auto"></a>

```typescript
public readonly auto: boolean;
```

- *Type:* boolean

Auto-run before `mise x` and `mise run`.

---

##### `depends`<sup>Optional</sup> <a name="depends" id="mise-projen.DepsProvider.property.depends"></a>

```typescript
public readonly depends: string[];
```

- *Type:* string[]

Other deps providers that must complete before this one runs.

---

##### `description`<sup>Optional</sup> <a name="description" id="mise-projen.DepsProvider.property.description"></a>

```typescript
public readonly description: string;
```

- *Type:* string

Description shown in output.

---

##### `dir`<sup>Optional</sup> <a name="dir" id="mise-projen.DepsProvider.property.dir"></a>

```typescript
public readonly dir: string;
```

- *Type:* string

Working directory for the command.

---

##### `env`<sup>Optional</sup> <a name="env" id="mise-projen.DepsProvider.property.env"></a>

```typescript
public readonly env: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

Environment variables to set.

---

##### `outputs`<sup>Optional</sup> <a name="outputs" id="mise-projen.DepsProvider.property.outputs"></a>

```typescript
public readonly outputs: string[];
```

- *Type:* string[]

Files/directories that should be newer than sources.

---

##### `run`<sup>Optional</sup> <a name="run" id="mise-projen.DepsProvider.property.run"></a>

```typescript
public readonly run: string;
```

- *Type:* string

Command to run when stale.

---

##### `skipIf`<sup>Optional</sup> <a name="skipIf" id="mise-projen.DepsProvider.property.skipIf"></a>

```typescript
public readonly skipIf: string;
```

- *Type:* string

Shell command that decides whether the provider is fresh: if it exits 0, `run` is skipped;

any other exit status runs it. Replaces the `sources` and `outputs` checks.

---

##### `sources`<sup>Optional</sup> <a name="sources" id="mise-projen.DepsProvider.property.sources"></a>

```typescript
public readonly sources: string[];
```

- *Type:* string[]

Files/patterns to check for changes.

---

##### `timeout`<sup>Optional</sup> <a name="timeout" id="mise-projen.DepsProvider.property.timeout"></a>

```typescript
public readonly timeout: string;
```

- *Type:* string

Timeout for the run command (e.g., "30s", "5m", "1h").

---

##### `upgrade`<sup>Optional</sup> <a name="upgrade" id="mise-projen.DepsProvider.property.upgrade"></a>

```typescript
public readonly upgrade: any;
```

- *Type:* any

Optional provider for mise deps upgrade, independent of installation.

---

### Doctor <a name="Doctor" id="mise-projen.Doctor"></a>

Project diagnostic checks, run explicitly with mise doctor project.

#### Initializer <a name="Initializer" id="mise-projen.Doctor.Initializer"></a>

```typescript
import { Doctor } from 'mise-projen'

const doctor: Doctor = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.Doctor.property.checks">checks</a></code> | <code>{[ key: string ]: <a href="#mise-projen.DoctorChecks">DoctorChecks</a>}</code> | Checks run by mise doctor project, keyed by check name. |

---

##### `checks`<sup>Optional</sup> <a name="checks" id="mise-projen.Doctor.property.checks"></a>

```typescript
public readonly checks: {[ key: string ]: DoctorChecks};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.DoctorChecks">DoctorChecks</a>}

Checks run by mise doctor project, keyed by check name.

---

### DoctorChecks <a name="DoctorChecks" id="mise-projen.DoctorChecks"></a>

A check: a command that passes when it exits zero.

#### Initializer <a name="Initializer" id="mise-projen.DoctorChecks.Initializer"></a>

```typescript
import { DoctorChecks } from 'mise-projen'

const doctorChecks: DoctorChecks = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.DoctorChecks.property.run">run</a></code> | <code>string</code> | Diagnostic command. |
| <code><a href="#mise-projen.DoctorChecks.property.depends">depends</a></code> | <code>string[]</code> | Names of checks that must pass first. |
| <code><a href="#mise-projen.DoctorChecks.property.description">description</a></code> | <code>string</code> | Human-readable requirement checked by the command. |
| <code><a href="#mise-projen.DoctorChecks.property.dir">dir</a></code> | <code>string</code> | Working directory. |
| <code><a href="#mise-projen.DoctorChecks.property.hint">hint</a></code> | <code>string</code> | Remediation guidance displayed on failure; |
| <code><a href="#mise-projen.DoctorChecks.property.os">os</a></code> | <code>string[]</code> | OS or OS/arch selectors; |
| <code><a href="#mise-projen.DoctorChecks.property.shell">shell</a></code> | <code>string</code> | Shell command, including the command flag, as in tasks. |
| <code><a href="#mise-projen.DoctorChecks.property.showOutput">showOutput</a></code> | <code>boolean</code> | Show what run wrote to stdout and stderr when the check fails or errors. |
| <code><a href="#mise-projen.DoctorChecks.property.skipIf">skipIf</a></code> | <code>string</code> | Shell command that decides whether the check applies: if it exits 0, the check is reported as skipped and run does not run; |
| <code><a href="#mise-projen.DoctorChecks.property.timeout">timeout</a></code> | <code>string</code> | Positive timeout for run, and separately for skip_if, such as 5s. |

---

##### `run`<sup>Required</sup> <a name="run" id="mise-projen.DoctorChecks.property.run"></a>

```typescript
public readonly run: string;
```

- *Type:* string

Diagnostic command.

Exit zero to pass; other exit codes fail.

---

##### `depends`<sup>Optional</sup> <a name="depends" id="mise-projen.DoctorChecks.property.depends"></a>

```typescript
public readonly depends: string[];
```

- *Type:* string[]

Names of checks that must pass first.

If one fails, errors or is blocked, this check is reported as blocked; if one is skipped, this check is skipped too. Its commands do not run in either case.

---

##### `description`<sup>Optional</sup> <a name="description" id="mise-projen.DoctorChecks.property.description"></a>

```typescript
public readonly description: string;
```

- *Type:* string

Human-readable requirement checked by the command.

---

##### `dir`<sup>Optional</sup> <a name="dir" id="mise-projen.DoctorChecks.property.dir"></a>

```typescript
public readonly dir: string;
```

- *Type:* string

Working directory.

Relative paths resolve from the declaring config's root (the invocation directory for global and system config); a leading ~/ and absolute paths are used as given.

---

##### `hint`<sup>Optional</sup> <a name="hint" id="mise-projen.DoctorChecks.property.hint"></a>

```typescript
public readonly hint: string;
```

- *Type:* string

Remediation guidance displayed on failure;

never executed.

---

##### `os`<sup>Optional</sup> <a name="os" id="mise-projen.DoctorChecks.property.os"></a>

```typescript
public readonly os: string[];
```

- *Type:* string[]

OS or OS/arch selectors;

omit to run everywhere.

---

##### `shell`<sup>Optional</sup> <a name="shell" id="mise-projen.DoctorChecks.property.shell"></a>

```typescript
public readonly shell: string;
```

- *Type:* string

Shell command, including the command flag, as in tasks.

---

##### `showOutput`<sup>Optional</sup> <a name="showOutput" id="mise-projen.DoctorChecks.property.showOutput"></a>

```typescript
public readonly showOutput: boolean;
```

- *Type:* boolean

Show what run wrote to stdout and stderr when the check fails or errors.

Off by default, because the output can contain credentials: mise hides only the values and URL credentials that it redacts elsewhere.

---

##### `skipIf`<sup>Optional</sup> <a name="skipIf" id="mise-projen.DoctorChecks.property.skipIf"></a>

```typescript
public readonly skipIf: string;
```

- *Type:* string

Shell command that decides whether the check applies: if it exits 0, the check is reported as skipped and run does not run;

any other exit status runs it.

---

##### `timeout`<sup>Optional</sup> <a name="timeout" id="mise-projen.DoctorChecks.property.timeout"></a>

```typescript
public readonly timeout: string;
```

- *Type:* string
- *Default:* 10s.

Positive timeout for run, and separately for skip_if, such as 5s.

Defaults to 10s.

---

### Env <a name="Env" id="mise-projen.Env"></a>

environment variables.

#### Initializer <a name="Initializer" id="mise-projen.Env.Initializer"></a>

```typescript
import { Env } from 'mise-projen'

const env: Env = { ... }
```


### Hooks <a name="Hooks" id="mise-projen.Hooks"></a>

hooks to run.

#### Initializer <a name="Initializer" id="mise-projen.Hooks.Initializer"></a>

```typescript
import { Hooks } from 'mise-projen'

const hooks: Hooks = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.Hooks.property.cd">cd</a></code> | <code>any[]</code> | hooks to run when an activated shell changes to a directory inside the project. |
| <code><a href="#mise-projen.Hooks.property.enter">enter</a></code> | <code>any[]</code> | hooks to run when an activated shell moves into the project. |
| <code><a href="#mise-projen.Hooks.property.leave">leave</a></code> | <code>any[]</code> | hooks to run when an activated shell moves out of the project. |
| <code><a href="#mise-projen.Hooks.property.postinstall">postinstall</a></code> | <code>any[]</code> | hooks to run after mise installs tools. |
| <code><a href="#mise-projen.Hooks.property.postuninstall">postuninstall</a></code> | <code>any[]</code> | hooks to run after mise removes installed tool versions. |
| <code><a href="#mise-projen.Hooks.property.preinstall">preinstall</a></code> | <code>any[]</code> | hooks to run before mise installs tools. |
| <code><a href="#mise-projen.Hooks.property.preuninstall">preuninstall</a></code> | <code>any[]</code> | hooks to run before mise removes installed tool versions. |

---

##### `cd`<sup>Optional</sup> <a name="cd" id="mise-projen.Hooks.property.cd"></a>

```typescript
public readonly cd: any[];
```

- *Type:* any[]

hooks to run when an activated shell changes to a directory inside the project.

---

##### `enter`<sup>Optional</sup> <a name="enter" id="mise-projen.Hooks.property.enter"></a>

```typescript
public readonly enter: any[];
```

- *Type:* any[]

hooks to run when an activated shell moves into the project.

---

##### `leave`<sup>Optional</sup> <a name="leave" id="mise-projen.Hooks.property.leave"></a>

```typescript
public readonly leave: any[];
```

- *Type:* any[]

hooks to run when an activated shell moves out of the project.

---

##### `postinstall`<sup>Optional</sup> <a name="postinstall" id="mise-projen.Hooks.property.postinstall"></a>

```typescript
public readonly postinstall: any[];
```

- *Type:* any[]

hooks to run after mise installs tools.

---

##### `postuninstall`<sup>Optional</sup> <a name="postuninstall" id="mise-projen.Hooks.property.postuninstall"></a>

```typescript
public readonly postuninstall: any[];
```

- *Type:* any[]

hooks to run after mise removes installed tool versions.

---

##### `preinstall`<sup>Optional</sup> <a name="preinstall" id="mise-projen.Hooks.property.preinstall"></a>

```typescript
public readonly preinstall: any[];
```

- *Type:* any[]

hooks to run before mise installs tools.

---

##### `preuninstall`<sup>Optional</sup> <a name="preuninstall" id="mise-projen.Hooks.property.preuninstall"></a>

```typescript
public readonly preuninstall: any[];
```

- *Type:* any[]

hooks to run before mise removes installed tool versions.

---

### LaunchdCalendarInterval <a name="LaunchdCalendarInterval" id="mise-projen.LaunchdCalendarInterval"></a>

calendar schedule fields for launchd StartCalendarInterval.

#### Initializer <a name="Initializer" id="mise-projen.LaunchdCalendarInterval.Initializer"></a>

```typescript
import { LaunchdCalendarInterval } from 'mise-projen'

const launchdCalendarInterval: LaunchdCalendarInterval = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.LaunchdCalendarInterval.property.day">day</a></code> | <code>number</code> | day of the month, 1-31; |
| <code><a href="#mise-projen.LaunchdCalendarInterval.property.hour">hour</a></code> | <code>number</code> | hour of the day, 0-23; |
| <code><a href="#mise-projen.LaunchdCalendarInterval.property.minute">minute</a></code> | <code>number</code> | minute of the hour, 0-59; |
| <code><a href="#mise-projen.LaunchdCalendarInterval.property.month">month</a></code> | <code>number</code> | month of the year, 1-12; |
| <code><a href="#mise-projen.LaunchdCalendarInterval.property.weekday">weekday</a></code> | <code>number</code> | day of the week, 0-7, where 0 and 7 are Sunday; |

---

##### `day`<sup>Optional</sup> <a name="day" id="mise-projen.LaunchdCalendarInterval.property.day"></a>

```typescript
public readonly day: number;
```

- *Type:* number

day of the month, 1-31;

every day when unset

---

##### `hour`<sup>Optional</sup> <a name="hour" id="mise-projen.LaunchdCalendarInterval.property.hour"></a>

```typescript
public readonly hour: number;
```

- *Type:* number

hour of the day, 0-23;

every hour when unset

---

##### `minute`<sup>Optional</sup> <a name="minute" id="mise-projen.LaunchdCalendarInterval.property.minute"></a>

```typescript
public readonly minute: number;
```

- *Type:* number

minute of the hour, 0-59;

every minute when unset

---

##### `month`<sup>Optional</sup> <a name="month" id="mise-projen.LaunchdCalendarInterval.property.month"></a>

```typescript
public readonly month: number;
```

- *Type:* number

month of the year, 1-12;

every month when unset

---

##### `weekday`<sup>Optional</sup> <a name="weekday" id="mise-projen.LaunchdCalendarInterval.property.weekday"></a>

```typescript
public readonly weekday: number;
```

- *Type:* number

day of the week, 0-7, where 0 and 7 are Sunday;

every day when unset

---

### LaunchdResourceLimits <a name="LaunchdResourceLimits" id="mise-projen.LaunchdResourceLimits"></a>

resource limits for launchd SoftResourceLimits and HardResourceLimits.

#### Initializer <a name="Initializer" id="mise-projen.LaunchdResourceLimits.Initializer"></a>

```typescript
import { LaunchdResourceLimits } from 'mise-projen'

const launchdResourceLimits: LaunchdResourceLimits = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.LaunchdResourceLimits.property.core">core</a></code> | <code>number</code> | write Core, the largest core file in bytes. |
| <code><a href="#mise-projen.LaunchdResourceLimits.property.cpu">cpu</a></code> | <code>number</code> | write CPU, the CPU time in seconds. |
| <code><a href="#mise-projen.LaunchdResourceLimits.property.data">data</a></code> | <code>number</code> | write Data, the data segment size in bytes. |
| <code><a href="#mise-projen.LaunchdResourceLimits.property.fileSize">fileSize</a></code> | <code>number</code> | write FileSize, the largest file the program may create in bytes. |
| <code><a href="#mise-projen.LaunchdResourceLimits.property.memoryLock">memoryLock</a></code> | <code>number</code> | write MemoryLock, the memory the program may lock in bytes. |
| <code><a href="#mise-projen.LaunchdResourceLimits.property.numberOfFiles">numberOfFiles</a></code> | <code>number</code> | write NumberOfFiles, the open file descriptors; |
| <code><a href="#mise-projen.LaunchdResourceLimits.property.numberOfProcesses">numberOfProcesses</a></code> | <code>number</code> | write NumberOfProcesses, the processes the user may run. |
| <code><a href="#mise-projen.LaunchdResourceLimits.property.residentSetSize">residentSetSize</a></code> | <code>number</code> | write ResidentSetSize, the resident memory in bytes. |
| <code><a href="#mise-projen.LaunchdResourceLimits.property.stack">stack</a></code> | <code>number</code> | write Stack, the stack size in bytes. |

---

##### `core`<sup>Optional</sup> <a name="core" id="mise-projen.LaunchdResourceLimits.property.core"></a>

```typescript
public readonly core: number;
```

- *Type:* number

write Core, the largest core file in bytes.

---

##### `cpu`<sup>Optional</sup> <a name="cpu" id="mise-projen.LaunchdResourceLimits.property.cpu"></a>

```typescript
public readonly cpu: number;
```

- *Type:* number

write CPU, the CPU time in seconds.

---

##### `data`<sup>Optional</sup> <a name="data" id="mise-projen.LaunchdResourceLimits.property.data"></a>

```typescript
public readonly data: number;
```

- *Type:* number

write Data, the data segment size in bytes.

---

##### `fileSize`<sup>Optional</sup> <a name="fileSize" id="mise-projen.LaunchdResourceLimits.property.fileSize"></a>

```typescript
public readonly fileSize: number;
```

- *Type:* number

write FileSize, the largest file the program may create in bytes.

---

##### `memoryLock`<sup>Optional</sup> <a name="memoryLock" id="mise-projen.LaunchdResourceLimits.property.memoryLock"></a>

```typescript
public readonly memoryLock: number;
```

- *Type:* number

write MemoryLock, the memory the program may lock in bytes.

---

##### `numberOfFiles`<sup>Optional</sup> <a name="numberOfFiles" id="mise-projen.LaunchdResourceLimits.property.numberOfFiles"></a>

```typescript
public readonly numberOfFiles: number;
```

- *Type:* number

write NumberOfFiles, the open file descriptors;

launchd starts agents with a soft limit of 256

---

##### `numberOfProcesses`<sup>Optional</sup> <a name="numberOfProcesses" id="mise-projen.LaunchdResourceLimits.property.numberOfProcesses"></a>

```typescript
public readonly numberOfProcesses: number;
```

- *Type:* number

write NumberOfProcesses, the processes the user may run.

---

##### `residentSetSize`<sup>Optional</sup> <a name="residentSetSize" id="mise-projen.LaunchdResourceLimits.property.residentSetSize"></a>

```typescript
public readonly residentSetSize: number;
```

- *Type:* number

write ResidentSetSize, the resident memory in bytes.

---

##### `stack`<sup>Optional</sup> <a name="stack" id="mise-projen.LaunchdResourceLimits.property.stack"></a>

```typescript
public readonly stack: number;
```

- *Type:* number

write Stack, the stack size in bytes.

---

### MiseFileOptions <a name="MiseFileOptions" id="mise-projen.MiseFileOptions"></a>

Options for `Mise` / `MiseFile`.

#### Initializer <a name="Initializer" id="mise-projen.MiseFileOptions.Initializer"></a>

```typescript
import { MiseFileOptions } from 'mise-projen'

const miseFileOptions: MiseFileOptions = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseFileOptions.property.config">config</a></code> | <code><a href="#mise-projen.MiseTomlSchema">MiseTomlSchema</a></code> | Initial mise configuration. |
| <code><a href="#mise-projen.MiseFileOptions.property.fileName">fileName</a></code> | <code>string</code> | Name of the mise config file. |

---

##### `config`<sup>Optional</sup> <a name="config" id="mise-projen.MiseFileOptions.property.config"></a>

```typescript
public readonly config: MiseTomlSchema;
```

- *Type:* <a href="#mise-projen.MiseTomlSchema">MiseTomlSchema</a>
- *Default:* {}

Initial mise configuration.

Further fragments can be merged in later via `merge()`, `addTools()`, or by
applying additional `Mise` mixins to the same project.

---

##### `fileName`<sup>Optional</sup> <a name="fileName" id="mise-projen.MiseFileOptions.property.fileName"></a>

```typescript
public readonly fileName: string;
```

- *Type:* string
- *Default:* "mise.toml"

Name of the mise config file.

---

### MiseOptions <a name="MiseOptions" id="mise-projen.MiseOptions"></a>

#### Initializer <a name="Initializer" id="mise-projen.MiseOptions.Initializer"></a>

```typescript
import { MiseOptions } from 'mise-projen'

const miseOptions: MiseOptions = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseOptions.property.config">config</a></code> | <code><a href="#mise-projen.MiseTomlSchema">MiseTomlSchema</a></code> | Initial mise configuration. |
| <code><a href="#mise-projen.MiseOptions.property.fileName">fileName</a></code> | <code>string</code> | Name of the mise config file. |
| <code><a href="#mise-projen.MiseOptions.property.autoDiscover">autoDiscover</a></code> | <code>boolean</code> | Whether to automatically discover tools in the project. |

---

##### `config`<sup>Optional</sup> <a name="config" id="mise-projen.MiseOptions.property.config"></a>

```typescript
public readonly config: MiseTomlSchema;
```

- *Type:* <a href="#mise-projen.MiseTomlSchema">MiseTomlSchema</a>
- *Default:* {}

Initial mise configuration.

Further fragments can be merged in later via `merge()`, `addTools()`, or by
applying additional `Mise` mixins to the same project.

---

##### `fileName`<sup>Optional</sup> <a name="fileName" id="mise-projen.MiseOptions.property.fileName"></a>

```typescript
public readonly fileName: string;
```

- *Type:* string
- *Default:* "mise.toml"

Name of the mise config file.

---

##### `autoDiscover`<sup>Optional</sup> <a name="autoDiscover" id="mise-projen.MiseOptions.property.autoDiscover"></a>

```typescript
public readonly autoDiscover: boolean;
```

- *Type:* boolean
- *Default:* true

Whether to automatically discover tools in the project.

---

### MiseTomlSchema <a name="MiseTomlSchema" id="mise-projen.MiseTomlSchema"></a>

config file for mise version manager (mise.toml).

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchema.Initializer"></a>

```typescript
import { MiseTomlSchema } from 'mise-projen'

const miseTomlSchema: MiseTomlSchema = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchema.property.alias">alias</a></code> | <code>{[ key: string ]: any}</code> | custom shorthands. |
| <code><a href="#mise-projen.MiseTomlSchema.property.bootstrap">bootstrap</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrap">MiseTomlSchemaBootstrap</a></code> | machine-global bootstrapping (system packages, repos, macOS defaults, launchd agents, login shell). |
| <code><a href="#mise-projen.MiseTomlSchema.property.completions">completions</a></code> | <code>{[ key: string ]: any}</code> | [experimental] shell completions for commands that active tools provide, keyed by the command; |
| <code><a href="#mise-projen.MiseTomlSchema.property.daemonGroups">daemonGroups</a></code> | <code>{[ key: string ]: any}</code> | [experimental] Named groups of project daemons. |
| <code><a href="#mise-projen.MiseTomlSchema.property.daemonProviders">daemonProviders</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaDaemonProviders">MiseTomlSchemaDaemonProviders</a>}</code> | [experimental] Shared servers owned by the user. |
| <code><a href="#mise-projen.MiseTomlSchema.property.daemons">daemons</a></code> | <code>{[ key: string ]: any}</code> | [experimental] Project daemons: custom pitchfork commands or managed presets. |
| <code><a href="#mise-projen.MiseTomlSchema.property.daemonsSettings">daemonsSettings</a></code> | <code><a href="#mise-projen.MiseTomlSchemaDaemonsSettings">MiseTomlSchemaDaemonsSettings</a></code> | [experimental] Project-wide daemon options. |
| <code><a href="#mise-projen.MiseTomlSchema.property.daemonTemplates">daemonTemplates</a></code> | <code>{[ key: string ]: any}</code> | [experimental] Named sets of daemon keys. |
| <code><a href="#mise-projen.MiseTomlSchema.property.deps">deps</a></code> | <code><a href="#mise-projen.MiseTomlSchemaDeps">MiseTomlSchemaDeps</a></code> | [experimental] configure deps providers. |
| <code><a href="#mise-projen.MiseTomlSchema.property.doctor">doctor</a></code> | <code><a href="#mise-projen.Doctor">Doctor</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchema.property.dotenv">dotenv</a></code> | <code>any</code> | dotenv file(s) to load. |
| <code><a href="#mise-projen.MiseTomlSchema.property.dotfileGroups">dotfileGroups</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaDotfileGroups">MiseTomlSchemaDotfileGroups</a>}</code> | named directory trees of dotfiles, applied with `mise dotfiles apply` or `mise bootstrap` while [bootstrap] dotfile_groups selects them (or is unset). |
| <code><a href="#mise-projen.MiseTomlSchema.property.dotfiles">dotfiles</a></code> | <code>{[ key: string ]: any}</code> | dotfiles applied with `mise dotfiles apply` or `mise bootstrap`, keyed by target path or a logical name when every variant overrides the target; |
| <code><a href="#mise-projen.MiseTomlSchema.property.env">env</a></code> | <code><a href="#mise-projen.Env">Env</a>[]</code> | environment variables to set. |
| <code><a href="#mise-projen.MiseTomlSchema.property.envFile">envFile</a></code> | <code>any</code> | dotenv file(s) to load. |
| <code><a href="#mise-projen.MiseTomlSchema.property.envPath">envPath</a></code> | <code>any</code> | PATH entries to add. |
| <code><a href="#mise-projen.MiseTomlSchema.property.experimentalMonorepoRoot">experimentalMonorepoRoot</a></code> | <code>boolean</code> | deprecated alias of monorepo_root. |
| <code><a href="#mise-projen.MiseTomlSchema.property.flake">flake</a></code> | <code><a href="#mise-projen.MiseTomlSchemaFlake">MiseTomlSchemaFlake</a></code> | [experimental] the flake development shell this project's environment includes, below the project's tools and [env]. |
| <code><a href="#mise-projen.MiseTomlSchema.property.history">history</a></code> | <code><a href="#mise-projen.MiseTomlSchemaHistory">MiseTomlSchemaHistory</a></code> | dotfiles history: what is never captured, reload commands, and the setup repository (https://mise.jdx.dev/dotfiles/history.html). |
| <code><a href="#mise-projen.MiseTomlSchema.property.hooks">hooks</a></code> | <code><a href="#mise-projen.Hooks">Hooks</a></code> | hooks to run on events like cd, enter, leave. |
| <code><a href="#mise-projen.MiseTomlSchema.property.include">include</a></code> | <code>any</code> | config files merged into this one, ranking just below it: a local path (relative to this file), git::<url>//<path>.toml?ref=<ref> oci::<registry>/<repo>[:tag\|@sha256:<digest>] (the artifact holds a mise.toml) or zip::<http(s) url> (a zip archive with a mise.toml at its root). Paranoid mode requires a commit sha or digest for remote includes (so it rejects zip::) and rejects local ones; otherwise a branch or tag is refreshed after fetch_remote_versions_cache. |
| <code><a href="#mise-projen.MiseTomlSchema.property.minVersion">minVersion</a></code> | <code>any</code> | minimum version of mise required to use this config. |
| <code><a href="#mise-projen.MiseTomlSchema.property.monorepo">monorepo</a></code> | <code><a href="#mise-projen.Monorepo">Monorepo</a></code> | configuration for monorepo task discovery. |
| <code><a href="#mise-projen.MiseTomlSchema.property.monorepoRoot">monorepoRoot</a></code> | <code>boolean</code> | marks this config as a monorepo root for task path syntax. |
| <code><a href="#mise-projen.MiseTomlSchema.property.oci">oci</a></code> | <code><a href="#mise-projen.MiseTomlSchemaOci">MiseTomlSchemaOci</a></code> | [experimental] configuration for `mise oci build`. |
| <code><a href="#mise-projen.MiseTomlSchema.property.packages">packages</a></code> | <code>{[ key: string ]: string}</code> | [experimental] native packages for this project, keyed by name or `provider:name` with provider-specific version requirements. |
| <code><a href="#mise-projen.MiseTomlSchema.property.plugins">plugins</a></code> | <code>{[ key: string ]: string}</code> | plugins to use. |
| <code><a href="#mise-projen.MiseTomlSchema.property.redactions">redactions</a></code> | <code>string[]</code> | env or vars keys to redact from logs. |
| <code><a href="#mise-projen.MiseTomlSchema.property.secrets">secrets</a></code> | <code><a href="#mise-projen.MiseTomlSchemaSecrets">MiseTomlSchemaSecrets</a></code> | [experimental] Sources for mise secrets: values resolved only when mise starts a task or `mise x` command that was granted them. |
| <code><a href="#mise-projen.MiseTomlSchema.property.settings">settings</a></code> | <code><a href="#mise-projen.Settings">Settings</a></code> | mise settings. |
| <code><a href="#mise-projen.MiseTomlSchema.property.shellAlias">shellAlias</a></code> | <code>{[ key: string ]: string}</code> | shell aliases. |
| <code><a href="#mise-projen.MiseTomlSchema.property.skills">skills</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaSkills">MiseTomlSchemaSkills</a>}</code> | [experimental] agent skills from a git repository, an installed npm package or a local directory, linked with `mise skills sync` and keyed by the name each is linked under. |
| <code><a href="#mise-projen.MiseTomlSchema.property.taskConfig">taskConfig</a></code> | <code><a href="#mise-projen.TaskConfig">TaskConfig</a></code> | configuration for task execution and management. |
| <code><a href="#mise-projen.MiseTomlSchema.property.tasks">tasks</a></code> | <code>{[ key: string ]: any}</code> | task runner tasks. |
| <code><a href="#mise-projen.MiseTomlSchema.property.taskTemplates">taskTemplates</a></code> | <code>{[ key: string ]: any}</code> | task templates that can be extended by tasks via extends. |
| <code><a href="#mise-projen.MiseTomlSchema.property.toolAlias">toolAlias</a></code> | <code>{[ key: string ]: any}</code> | Tool version aliases. |
| <code><a href="#mise-projen.MiseTomlSchema.property.toolConfig">toolConfig</a></code> | <code><a href="#mise-projen.ToolConfig">ToolConfig</a></code> | policy for tools declared by this config root. |
| <code><a href="#mise-projen.MiseTomlSchema.property.tools">tools</a></code> | <code>{[ key: string ]: any[]}</code> | dev tools to use. |
| <code><a href="#mise-projen.MiseTomlSchema.property.upgradePrs">upgradePrs</a></code> | <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs">MiseTomlSchemaUpgradePrs</a></code> | [experimental] groups that split `mise upgrade --pr` into one pull request each. |
| <code><a href="#mise-projen.MiseTomlSchema.property.vars">vars</a></code> | <code><a href="#mise-projen.Vars">Vars</a></code> | variables to set for use in config templates. |
| <code><a href="#mise-projen.MiseTomlSchema.property.watchFiles">watchFiles</a></code> | <code>any[]</code> | files to watch for changes and run scripts when modified. |
| <code><a href="#mise-projen.MiseTomlSchema.property.wrappers">wrappers</a></code> | <code>{[ key: string ]: any}</code> | commands that intercept a binary name before delegating to the active toolset. |

---

##### `alias`<sup>Optional</sup> <a name="alias" id="mise-projen.MiseTomlSchema.property.alias"></a>

```typescript
public readonly alias: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

custom shorthands.

---

##### `bootstrap`<sup>Optional</sup> <a name="bootstrap" id="mise-projen.MiseTomlSchema.property.bootstrap"></a>

```typescript
public readonly bootstrap: MiseTomlSchemaBootstrap;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrap">MiseTomlSchemaBootstrap</a>

machine-global bootstrapping (system packages, repos, macOS defaults, launchd agents, login shell).

---

##### `completions`<sup>Optional</sup> <a name="completions" id="mise-projen.MiseTomlSchema.property.completions"></a>

```typescript
public readonly completions: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[experimental] shell completions for commands that active tools provide, keyed by the command;

registered while the tool is active, in shells mise is activated in

---

##### `daemonGroups`<sup>Optional</sup> <a name="daemonGroups" id="mise-projen.MiseTomlSchema.property.daemonGroups"></a>

```typescript
public readonly daemonGroups: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[experimental] Named groups of project daemons.

Members are daemon names or other group names declared in the same project.

---

##### `daemonProviders`<sup>Optional</sup> <a name="daemonProviders" id="mise-projen.MiseTomlSchema.property.daemonProviders"></a>

```typescript
public readonly daemonProviders: {[ key: string ]: MiseTomlSchemaDaemonProviders};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaDaemonProviders">MiseTomlSchemaDaemonProviders</a>}

[experimental] Shared servers owned by the user.

Only allowed in global configuration.

---

##### `daemons`<sup>Optional</sup> <a name="daemons" id="mise-projen.MiseTomlSchema.property.daemons"></a>

```typescript
public readonly daemons: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[experimental] Project daemons: custom pitchfork commands or managed presets.

---

##### `daemonsSettings`<sup>Optional</sup> <a name="daemonsSettings" id="mise-projen.MiseTomlSchema.property.daemonsSettings"></a>

```typescript
public readonly daemonsSettings: MiseTomlSchemaDaemonsSettings;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaDaemonsSettings">MiseTomlSchemaDaemonsSettings</a>

[experimental] Project-wide daemon options.

---

##### `daemonTemplates`<sup>Optional</sup> <a name="daemonTemplates" id="mise-projen.MiseTomlSchema.property.daemonTemplates"></a>

```typescript
public readonly daemonTemplates: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[experimental] Named sets of daemon keys.

A daemon inherits one with `extends` and sets only what differs.

---

##### `deps`<sup>Optional</sup> <a name="deps" id="mise-projen.MiseTomlSchema.property.deps"></a>

```typescript
public readonly deps: MiseTomlSchemaDeps;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaDeps">MiseTomlSchemaDeps</a>

[experimental] configure deps providers.

---

##### `doctor`<sup>Optional</sup> <a name="doctor" id="mise-projen.MiseTomlSchema.property.doctor"></a>

```typescript
public readonly doctor: Doctor;
```

- *Type:* <a href="#mise-projen.Doctor">Doctor</a>

---

##### `dotenv`<sup>Optional</sup> <a name="dotenv" id="mise-projen.MiseTomlSchema.property.dotenv"></a>

```typescript
public readonly dotenv: any;
```

- *Type:* any

dotenv file(s) to load.

Deprecated; use env._.file instead. This will be removed in mise 2027.4.0.

---

##### `dotfileGroups`<sup>Optional</sup> <a name="dotfileGroups" id="mise-projen.MiseTomlSchema.property.dotfileGroups"></a>

```typescript
public readonly dotfileGroups: {[ key: string ]: MiseTomlSchemaDotfileGroups};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaDotfileGroups">MiseTomlSchemaDotfileGroups</a>}

named directory trees of dotfiles, applied with `mise dotfiles apply` or `mise bootstrap` while [bootstrap] dotfile_groups selects them (or is unset).

---

##### `dotfiles`<sup>Optional</sup> <a name="dotfiles" id="mise-projen.MiseTomlSchema.property.dotfiles"></a>

```typescript
public readonly dotfiles: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

dotfiles applied with `mise dotfiles apply` or `mise bootstrap`, keyed by target path or a logical name when every variant overrides the target;

an omitted source for the latter resolves the relative key under dotfiles.root

---

##### `env`<sup>Optional</sup> <a name="env" id="mise-projen.MiseTomlSchema.property.env"></a>

```typescript
public readonly env: Env[];
```

- *Type:* <a href="#mise-projen.Env">Env</a>[]

environment variables to set.

---

##### `envFile`<sup>Optional</sup> <a name="envFile" id="mise-projen.MiseTomlSchema.property.envFile"></a>

```typescript
public readonly envFile: any;
```

- *Type:* any

dotenv file(s) to load.

Deprecated; use env._.file instead. This will be removed in mise 2027.4.0.

---

##### `envPath`<sup>Optional</sup> <a name="envPath" id="mise-projen.MiseTomlSchema.property.envPath"></a>

```typescript
public readonly envPath: any;
```

- *Type:* any

PATH entries to add.

Deprecated; use env._.path instead. This will be removed in mise 2027.4.0.

---

##### `experimentalMonorepoRoot`<sup>Optional</sup> <a name="experimentalMonorepoRoot" id="mise-projen.MiseTomlSchema.property.experimentalMonorepoRoot"></a>

```typescript
public readonly experimentalMonorepoRoot: boolean;
```

- *Type:* boolean

deprecated alias of monorepo_root.

---

##### `flake`<sup>Optional</sup> <a name="flake" id="mise-projen.MiseTomlSchema.property.flake"></a>

```typescript
public readonly flake: MiseTomlSchemaFlake;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaFlake">MiseTomlSchemaFlake</a>

[experimental] the flake development shell this project's environment includes, below the project's tools and [env].

`mise activate`, `mise exec`, `mise run` and `mise env` use it; `mise install` prepares it. Only for project config

---

##### `history`<sup>Optional</sup> <a name="history" id="mise-projen.MiseTomlSchema.property.history"></a>

```typescript
public readonly history: MiseTomlSchemaHistory;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaHistory">MiseTomlSchemaHistory</a>

dotfiles history: what is never captured, reload commands, and the setup repository (https://mise.jdx.dev/dotfiles/history.html).

---

##### `hooks`<sup>Optional</sup> <a name="hooks" id="mise-projen.MiseTomlSchema.property.hooks"></a>

```typescript
public readonly hooks: Hooks;
```

- *Type:* <a href="#mise-projen.Hooks">Hooks</a>

hooks to run on events like cd, enter, leave.

---

##### `include`<sup>Optional</sup> <a name="include" id="mise-projen.MiseTomlSchema.property.include"></a>

```typescript
public readonly include: any;
```

- *Type:* any

config files merged into this one, ranking just below it: a local path (relative to this file), git::<url>//<path>.toml?ref=<ref> oci::<registry>/<repo>[:tag|@sha256:<digest>] (the artifact holds a mise.toml) or zip::<http(s) url> (a zip archive with a mise.toml at its root). Paranoid mode requires a commit sha or digest for remote includes (so it rejects zip::) and rejects local ones; otherwise a branch or tag is refreshed after fetch_remote_versions_cache.

---

##### `minVersion`<sup>Optional</sup> <a name="minVersion" id="mise-projen.MiseTomlSchema.property.minVersion"></a>

```typescript
public readonly minVersion: any;
```

- *Type:* any

minimum version of mise required to use this config.

---

##### `monorepo`<sup>Optional</sup> <a name="monorepo" id="mise-projen.MiseTomlSchema.property.monorepo"></a>

```typescript
public readonly monorepo: Monorepo;
```

- *Type:* <a href="#mise-projen.Monorepo">Monorepo</a>

configuration for monorepo task discovery.

---

##### `monorepoRoot`<sup>Optional</sup> <a name="monorepoRoot" id="mise-projen.MiseTomlSchema.property.monorepoRoot"></a>

```typescript
public readonly monorepoRoot: boolean;
```

- *Type:* boolean

marks this config as a monorepo root for task path syntax.

---

##### `oci`<sup>Optional</sup> <a name="oci" id="mise-projen.MiseTomlSchema.property.oci"></a>

```typescript
public readonly oci: MiseTomlSchemaOci;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaOci">MiseTomlSchemaOci</a>

[experimental] configuration for `mise oci build`.

---

##### `packages`<sup>Optional</sup> <a name="packages" id="mise-projen.MiseTomlSchema.property.packages"></a>

```typescript
public readonly packages: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

[experimental] native packages for this project, keyed by name or `provider:name` with provider-specific version requirements.

---

##### `plugins`<sup>Optional</sup> <a name="plugins" id="mise-projen.MiseTomlSchema.property.plugins"></a>

```typescript
public readonly plugins: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

plugins to use.

---

##### `redactions`<sup>Optional</sup> <a name="redactions" id="mise-projen.MiseTomlSchema.property.redactions"></a>

```typescript
public readonly redactions: string[];
```

- *Type:* string[]

env or vars keys to redact from logs.

---

##### `secrets`<sup>Optional</sup> <a name="secrets" id="mise-projen.MiseTomlSchema.property.secrets"></a>

```typescript
public readonly secrets: MiseTomlSchemaSecrets;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaSecrets">MiseTomlSchemaSecrets</a>

[experimental] Sources for mise secrets: values resolved only when mise starts a task or `mise x` command that was granted them.

Project config only.

---

##### `settings`<sup>Optional</sup> <a name="settings" id="mise-projen.MiseTomlSchema.property.settings"></a>

```typescript
public readonly settings: Settings;
```

- *Type:* <a href="#mise-projen.Settings">Settings</a>

mise settings.

---

##### `shellAlias`<sup>Optional</sup> <a name="shellAlias" id="mise-projen.MiseTomlSchema.property.shellAlias"></a>

```typescript
public readonly shellAlias: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

shell aliases.

---

##### `skills`<sup>Optional</sup> <a name="skills" id="mise-projen.MiseTomlSchema.property.skills"></a>

```typescript
public readonly skills: {[ key: string ]: MiseTomlSchemaSkills};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaSkills">MiseTomlSchemaSkills</a>}

[experimental] agent skills from a git repository, an installed npm package or a local directory, linked with `mise skills sync` and keyed by the name each is linked under.

---

##### `taskConfig`<sup>Optional</sup> <a name="taskConfig" id="mise-projen.MiseTomlSchema.property.taskConfig"></a>

```typescript
public readonly taskConfig: TaskConfig;
```

- *Type:* <a href="#mise-projen.TaskConfig">TaskConfig</a>

configuration for task execution and management.

---

##### `tasks`<sup>Optional</sup> <a name="tasks" id="mise-projen.MiseTomlSchema.property.tasks"></a>

```typescript
public readonly tasks: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

task runner tasks.

---

##### `taskTemplates`<sup>Optional</sup> <a name="taskTemplates" id="mise-projen.MiseTomlSchema.property.taskTemplates"></a>

```typescript
public readonly taskTemplates: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

task templates that can be extended by tasks via extends.

---

##### `toolAlias`<sup>Optional</sup> <a name="toolAlias" id="mise-projen.MiseTomlSchema.property.toolAlias"></a>

```typescript
public readonly toolAlias: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

Tool version aliases.

---

##### `toolConfig`<sup>Optional</sup> <a name="toolConfig" id="mise-projen.MiseTomlSchema.property.toolConfig"></a>

```typescript
public readonly toolConfig: ToolConfig;
```

- *Type:* <a href="#mise-projen.ToolConfig">ToolConfig</a>

policy for tools declared by this config root.

---

##### `tools`<sup>Optional</sup> <a name="tools" id="mise-projen.MiseTomlSchema.property.tools"></a>

```typescript
public readonly tools: {[ key: string ]: any[]};
```

- *Type:* {[ key: string ]: any[]}

dev tools to use.

---

##### `upgradePrs`<sup>Optional</sup> <a name="upgradePrs" id="mise-projen.MiseTomlSchema.property.upgradePrs"></a>

```typescript
public readonly upgradePrs: MiseTomlSchemaUpgradePrs;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaUpgradePrs">MiseTomlSchemaUpgradePrs</a>

[experimental] groups that split `mise upgrade --pr` into one pull request each.

---

##### `vars`<sup>Optional</sup> <a name="vars" id="mise-projen.MiseTomlSchema.property.vars"></a>

```typescript
public readonly vars: Vars;
```

- *Type:* <a href="#mise-projen.Vars">Vars</a>

variables to set for use in config templates.

---

##### `watchFiles`<sup>Optional</sup> <a name="watchFiles" id="mise-projen.MiseTomlSchema.property.watchFiles"></a>

```typescript
public readonly watchFiles: any[];
```

- *Type:* any[]

files to watch for changes and run scripts when modified.

---

##### `wrappers`<sup>Optional</sup> <a name="wrappers" id="mise-projen.MiseTomlSchema.property.wrappers"></a>

```typescript
public readonly wrappers: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

commands that intercept a binary name before delegating to the active toolset.

---

### MiseTomlSchemaBootstrap <a name="MiseTomlSchemaBootstrap" id="mise-projen.MiseTomlSchemaBootstrap"></a>

machine-global bootstrapping (system packages, repos, macOS defaults, launchd agents, login shell).

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrap.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrap } from 'mise-projen'

const miseTomlSchemaBootstrap: MiseTomlSchemaBootstrap = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.apt">apt</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapApt">MiseTomlSchemaBootstrapApt</a></code> | apt-specific bootstrap package config. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.brew">brew</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapBrew">MiseTomlSchemaBootstrapBrew</a></code> | Homebrew-specific bootstrap package config. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.compose">compose</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapCompose">MiseTomlSchemaBootstrapCompose</a>}</code> | Docker Compose projects managed with `mise bootstrap compose`, keyed by project name. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.configRoots">configRoots</a></code> | <code>string[]</code> | deprecated and will be removed in mise 2027.3.3; move each selected root into a conf.d folder instead (https://mise.jdx.dev/configuration.html#conf-d-folders). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.directories">directories</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapDirectories">MiseTomlSchemaBootstrapDirectories</a>}</code> | Managed system directories keyed by absolute target path. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.dnf">dnf</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapDnf">MiseTomlSchemaBootstrapDnf</a></code> | dnf-specific bootstrap package config. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.dotfileGroups">dotfileGroups</a></code> | <code>string[]</code> | the dotfile groups this machine applies; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.files">files</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapFiles">MiseTomlSchemaBootstrapFiles</a>}</code> | Managed system files keyed by absolute target path. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.groups">groups</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapGroups">MiseTomlSchemaBootstrapGroups</a>}</code> | local groups that bootstrap creates or removes, keyed by group name. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.hooks">hooks</a></code> | <code><a href="#mise-projen.BootstrapHooks">BootstrapHooks</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.linux">linux</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinux">MiseTomlSchemaBootstrapLinux</a></code> | Linux-specific bootstrap config. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.macos">macos</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacos">MiseTomlSchemaBootstrapMacos</a></code> | macOS-specific bootstrap config. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.miseShellActivate">miseShellActivate</a></code> | <code><a href="#mise-projen.BootstrapMiseShellActivate">BootstrapMiseShellActivate</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.packages">packages</a></code> | <code>{[ key: string ]: any}</code> | system packages to install with `mise bootstrap packages apply`, keyed by "manager:package", or by a bare package name that mise installs with one manager chosen from system_packages.prefer (e.g. "apt:libssl-dev", "brew:postgresql@17", "dnf:openssl-devel", "pacman:base-devel"). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.plugins">plugins</a></code> | <code>{[ key: string ]: any}</code> | package manager plugins to install with `mise bootstrap plugins apply`, keyed by manager name. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.remote">remote</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote">MiseTomlSchemaBootstrapRemote</a></code> | OpenSSH targets used by `mise bootstrap remote`. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.repeat">repeat</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapRepeat">MiseTomlSchemaBootstrapRepeat</a>}</code> | entries declared once and applied once per item, such as one LaunchDaemon, directory and user per CI runner, keyed by a name for the block; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.repos">repos</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapRepos">MiseTomlSchemaBootstrapRepos</a>}</code> | git repositories to clone or update with `mise bootstrap repos apply`, keyed by target path. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.secrets">secrets</a></code> | <code>{[ key: string ]: any}</code> | sensitive bootstrap inputs read from environment variables, keyed by secret name. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.services">services</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapServices">MiseTomlSchemaBootstrapServices</a>}</code> | System services and portable user services managed by mise bootstrap, keyed by service name. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.settings">settings</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettings">MiseTomlSchemaBootstrapSettings</a></code> | settings that mise bootstrap applies: the built-in git, host and macos, and each bootstrap settings plugin's, keyed by plugin name; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.ssh">ssh</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSsh">MiseTomlSchemaBootstrapSsh</a></code> | SSH trust: the keys that may log in as each user, and the current user's client Host entries. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.tools">tools</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapTools">MiseTomlSchemaBootstrapTools</a>}</code> | tools that mise bootstrap installs as another account, keyed by account name. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.user">user</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapUser">MiseTomlSchemaBootstrapUser</a></code> | current-user bootstrap settings. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.users">users</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapUsers">MiseTomlSchemaBootstrapUsers</a>}</code> | local users that bootstrap creates or removes, keyed by user name. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrap.property.windows">windows</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindows">MiseTomlSchemaBootstrapWindows</a></code> | Windows-specific machine bootstrap config. |

---

##### `apt`<sup>Optional</sup> <a name="apt" id="mise-projen.MiseTomlSchemaBootstrap.property.apt"></a>

```typescript
public readonly apt: MiseTomlSchemaBootstrapApt;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapApt">MiseTomlSchemaBootstrapApt</a>

apt-specific bootstrap package config.

---

##### `brew`<sup>Optional</sup> <a name="brew" id="mise-projen.MiseTomlSchemaBootstrap.property.brew"></a>

```typescript
public readonly brew: MiseTomlSchemaBootstrapBrew;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapBrew">MiseTomlSchemaBootstrapBrew</a>

Homebrew-specific bootstrap package config.

---

##### `compose`<sup>Optional</sup> <a name="compose" id="mise-projen.MiseTomlSchemaBootstrap.property.compose"></a>

```typescript
public readonly compose: {[ key: string ]: MiseTomlSchemaBootstrapCompose};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapCompose">MiseTomlSchemaBootstrapCompose</a>}

Docker Compose projects managed with `mise bootstrap compose`, keyed by project name.

Text fields support Tera templates.

---

##### `configRoots`<sup>Optional</sup> <a name="configRoots" id="mise-projen.MiseTomlSchemaBootstrap.property.configRoots"></a>

```typescript
public readonly configRoots: string[];
```

- *Type:* string[]

deprecated and will be removed in mise 2027.3.3; move each selected root into a conf.d folder instead (https://mise.jdx.dev/configuration.html#conf-d-folders).

---

##### `directories`<sup>Optional</sup> <a name="directories" id="mise-projen.MiseTomlSchemaBootstrap.property.directories"></a>

```typescript
public readonly directories: {[ key: string ]: MiseTomlSchemaBootstrapDirectories};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapDirectories">MiseTomlSchemaBootstrapDirectories</a>}

Managed system directories keyed by absolute target path.

---

##### `dnf`<sup>Optional</sup> <a name="dnf" id="mise-projen.MiseTomlSchemaBootstrap.property.dnf"></a>

```typescript
public readonly dnf: MiseTomlSchemaBootstrapDnf;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapDnf">MiseTomlSchemaBootstrapDnf</a>

dnf-specific bootstrap package config.

---

##### `dotfileGroups`<sup>Optional</sup> <a name="dotfileGroups" id="mise-projen.MiseTomlSchemaBootstrap.property.dotfileGroups"></a>

```typescript
public readonly dotfileGroups: string[];
```

- *Type:* string[]

the dotfile groups this machine applies;

when unset, every group applies. Entries without a group always apply, and a more local config's list replaces the others

---

##### `files`<sup>Optional</sup> <a name="files" id="mise-projen.MiseTomlSchemaBootstrap.property.files"></a>

```typescript
public readonly files: {[ key: string ]: MiseTomlSchemaBootstrapFiles};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapFiles">MiseTomlSchemaBootstrapFiles</a>}

Managed system files keyed by absolute target path.

---

##### `groups`<sup>Optional</sup> <a name="groups" id="mise-projen.MiseTomlSchemaBootstrap.property.groups"></a>

```typescript
public readonly groups: {[ key: string ]: MiseTomlSchemaBootstrapGroups};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapGroups">MiseTomlSchemaBootstrapGroups</a>}

local groups that bootstrap creates or removes, keyed by group name.

---

##### `hooks`<sup>Optional</sup> <a name="hooks" id="mise-projen.MiseTomlSchemaBootstrap.property.hooks"></a>

```typescript
public readonly hooks: BootstrapHooks;
```

- *Type:* <a href="#mise-projen.BootstrapHooks">BootstrapHooks</a>

---

##### `linux`<sup>Optional</sup> <a name="linux" id="mise-projen.MiseTomlSchemaBootstrap.property.linux"></a>

```typescript
public readonly linux: MiseTomlSchemaBootstrapLinux;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinux">MiseTomlSchemaBootstrapLinux</a>

Linux-specific bootstrap config.

---

##### `macos`<sup>Optional</sup> <a name="macos" id="mise-projen.MiseTomlSchemaBootstrap.property.macos"></a>

```typescript
public readonly macos: MiseTomlSchemaBootstrapMacos;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacos">MiseTomlSchemaBootstrapMacos</a>

macOS-specific bootstrap config.

---

##### `miseShellActivate`<sup>Optional</sup> <a name="miseShellActivate" id="mise-projen.MiseTomlSchemaBootstrap.property.miseShellActivate"></a>

```typescript
public readonly miseShellActivate: BootstrapMiseShellActivate;
```

- *Type:* <a href="#mise-projen.BootstrapMiseShellActivate">BootstrapMiseShellActivate</a>

---

##### `packages`<sup>Optional</sup> <a name="packages" id="mise-projen.MiseTomlSchemaBootstrap.property.packages"></a>

```typescript
public readonly packages: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

system packages to install with `mise bootstrap packages apply`, keyed by "manager:package", or by a bare package name that mise installs with one manager chosen from system_packages.prefer (e.g. "apt:libssl-dev", "brew:postgresql@17", "dnf:openssl-devel", "pacman:base-devel").

---

##### `plugins`<sup>Optional</sup> <a name="plugins" id="mise-projen.MiseTomlSchemaBootstrap.property.plugins"></a>

```typescript
public readonly plugins: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

package manager plugins to install with `mise bootstrap plugins apply`, keyed by manager name.

---

##### `remote`<sup>Optional</sup> <a name="remote" id="mise-projen.MiseTomlSchemaBootstrap.property.remote"></a>

```typescript
public readonly remote: MiseTomlSchemaBootstrapRemote;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapRemote">MiseTomlSchemaBootstrapRemote</a>

OpenSSH targets used by `mise bootstrap remote`.

---

##### `repeat`<sup>Optional</sup> <a name="repeat" id="mise-projen.MiseTomlSchemaBootstrap.property.repeat"></a>

```typescript
public readonly repeat: {[ key: string ]: MiseTomlSchemaBootstrapRepeat};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapRepeat">MiseTomlSchemaBootstrapRepeat</a>}

entries declared once and applied once per item, such as one LaunchDaemon, directory and user per CI runner, keyed by a name for the block;

the count can come from the host's inventory vars

---

##### `repos`<sup>Optional</sup> <a name="repos" id="mise-projen.MiseTomlSchemaBootstrap.property.repos"></a>

```typescript
public readonly repos: {[ key: string ]: MiseTomlSchemaBootstrapRepos};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapRepos">MiseTomlSchemaBootstrapRepos</a>}

git repositories to clone or update with `mise bootstrap repos apply`, keyed by target path.

---

##### `secrets`<sup>Optional</sup> <a name="secrets" id="mise-projen.MiseTomlSchemaBootstrap.property.secrets"></a>

```typescript
public readonly secrets: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

sensitive bootstrap inputs read from environment variables, keyed by secret name.

---

##### `services`<sup>Optional</sup> <a name="services" id="mise-projen.MiseTomlSchemaBootstrap.property.services"></a>

```typescript
public readonly services: {[ key: string ]: MiseTomlSchemaBootstrapServices};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapServices">MiseTomlSchemaBootstrapServices</a>}

System services and portable user services managed by mise bootstrap, keyed by service name.

---

##### `settings`<sup>Optional</sup> <a name="settings" id="mise-projen.MiseTomlSchemaBootstrap.property.settings"></a>

```typescript
public readonly settings: MiseTomlSchemaBootstrapSettings;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSettings">MiseTomlSchemaBootstrapSettings</a>

settings that mise bootstrap applies: the built-in git, host and macos, and each bootstrap settings plugin's, keyed by plugin name;

which keys a plugin accepts is up to the plugin

---

##### `ssh`<sup>Optional</sup> <a name="ssh" id="mise-projen.MiseTomlSchemaBootstrap.property.ssh"></a>

```typescript
public readonly ssh: MiseTomlSchemaBootstrapSsh;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSsh">MiseTomlSchemaBootstrapSsh</a>

SSH trust: the keys that may log in as each user, and the current user's client Host entries.

---

##### `tools`<sup>Optional</sup> <a name="tools" id="mise-projen.MiseTomlSchemaBootstrap.property.tools"></a>

```typescript
public readonly tools: {[ key: string ]: MiseTomlSchemaBootstrapTools};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapTools">MiseTomlSchemaBootstrapTools</a>}

tools that mise bootstrap installs as another account, keyed by account name.

---

##### `user`<sup>Optional</sup> <a name="user" id="mise-projen.MiseTomlSchemaBootstrap.property.user"></a>

```typescript
public readonly user: MiseTomlSchemaBootstrapUser;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapUser">MiseTomlSchemaBootstrapUser</a>

current-user bootstrap settings.

---

##### `users`<sup>Optional</sup> <a name="users" id="mise-projen.MiseTomlSchemaBootstrap.property.users"></a>

```typescript
public readonly users: {[ key: string ]: MiseTomlSchemaBootstrapUsers};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapUsers">MiseTomlSchemaBootstrapUsers</a>}

local users that bootstrap creates or removes, keyed by user name.

---

##### `windows`<sup>Optional</sup> <a name="windows" id="mise-projen.MiseTomlSchemaBootstrap.property.windows"></a>

```typescript
public readonly windows: MiseTomlSchemaBootstrapWindows;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapWindows">MiseTomlSchemaBootstrapWindows</a>

Windows-specific machine bootstrap config.

---

### MiseTomlSchemaBootstrapApt <a name="MiseTomlSchemaBootstrapApt" id="mise-projen.MiseTomlSchemaBootstrapApt"></a>

apt-specific bootstrap package config.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapApt.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapApt } from 'mise-projen'

const miseTomlSchemaBootstrapApt: MiseTomlSchemaBootstrapApt = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapApt.property.sources">sources</a></code> | <code>{[ key: string ]: <a href="#mise-projen.BootstrapAptSources">BootstrapAptSources</a>}</code> | *No description.* |

---

##### `sources`<sup>Optional</sup> <a name="sources" id="mise-projen.MiseTomlSchemaBootstrapApt.property.sources"></a>

```typescript
public readonly sources: {[ key: string ]: BootstrapAptSources};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.BootstrapAptSources">BootstrapAptSources</a>}

---

### MiseTomlSchemaBootstrapBrew <a name="MiseTomlSchemaBootstrapBrew" id="mise-projen.MiseTomlSchemaBootstrapBrew"></a>

Homebrew-specific bootstrap package config.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapBrew.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapBrew } from 'mise-projen'

const miseTomlSchemaBootstrapBrew: MiseTomlSchemaBootstrapBrew = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapBrew.property.adopt">adopt</a></code> | <code>boolean</code> | adopt existing app artifacts by default for configured brew-cask packages. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapBrew.property.homebrewMetadata">homebrewMetadata</a></code> | <code>boolean</code> | write Homebrew's cask metadata after mise installs a brew-cask package, so `brew upgrade` and `brew outdated` manage it afterwards. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapBrew.property.taps">taps</a></code> | <code>{[ key: string ]: string}</code> | Homebrew tap names mapped to custom git URLs. |

---

##### `adopt`<sup>Optional</sup> <a name="adopt" id="mise-projen.MiseTomlSchemaBootstrapBrew.property.adopt"></a>

```typescript
public readonly adopt: boolean;
```

- *Type:* boolean

adopt existing app artifacts by default for configured brew-cask packages.

---

##### `homebrewMetadata`<sup>Optional</sup> <a name="homebrewMetadata" id="mise-projen.MiseTomlSchemaBootstrapBrew.property.homebrewMetadata"></a>

```typescript
public readonly homebrewMetadata: boolean;
```

- *Type:* boolean

write Homebrew's cask metadata after mise installs a brew-cask package, so `brew upgrade` and `brew outdated` manage it afterwards.

---

##### `taps`<sup>Optional</sup> <a name="taps" id="mise-projen.MiseTomlSchemaBootstrapBrew.property.taps"></a>

```typescript
public readonly taps: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

Homebrew tap names mapped to custom git URLs.

---

### MiseTomlSchemaBootstrapCompose <a name="MiseTomlSchemaBootstrapCompose" id="mise-projen.MiseTomlSchemaBootstrapCompose"></a>

Docker Compose project that mise brings up, stops, or removes.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapCompose.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapCompose } from 'mise-projen'

const miseTomlSchemaBootstrapCompose: MiseTomlSchemaBootstrapCompose = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.buildValue">buildValue</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeBuild">MiseTomlSchemaBootstrapComposeBuild</a></code> | auto lets Compose decide, always passes --build, never passes --no-build. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.command">command</a></code> | <code>string[]</code> | standalone Compose command. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.dependsOn">dependsOn</a></code> | <code>string[]</code> | bootstrap resource dependencies. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.downImages">downImages</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeDownImages">MiseTomlSchemaBootstrapComposeDownImages</a></code> | images compose down removes, passed as --rmi. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.downVolumes">downVolumes</a></code> | <code>boolean</code> | pass --volumes to compose down, removing the project's volumes. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.engineCommand">engineCommand</a></code> | <code>string[]</code> | container engine command. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.envFiles">envFiles</a></code> | <code>string[]</code> | environment file paths relative to project_dir unless absolute. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.files">files</a></code> | <code>string[]</code> | Compose file paths relative to project_dir unless absolute. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.oneshot">oneshot</a></code> | <code>string[]</code> | services that run once and count as converged after exiting with code 0; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.profiles">profiles</a></code> | <code>string[]</code> | Compose profiles to enable, passed with --profile. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.projectDir">projectDir</a></code> | <code>string</code> | absolute directory containing the Compose project. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.projectName">projectName</a></code> | <code>string</code> | optional Compose project name. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.pull">pull</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposePull">MiseTomlSchemaBootstrapComposePull</a></code> | image pull policy passed to compose up as --pull. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.recreate">recreate</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeRecreate">MiseTomlSchemaBootstrapComposeRecreate</a></code> | auto lets Compose decide, always passes --force-recreate, never passes --no-recreate. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.removeOrphans">removeOrphans</a></code> | <code>boolean</code> | remove containers for services that are no longer in the Compose model. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.renewAnonymousVolumes">renewAnonymousVolumes</a></code> | <code>boolean</code> | pass --renew-anon-volumes to compose up, recreating anonymous volumes. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.secrets">secrets</a></code> | <code>string[]</code> | names of [bootstrap.secrets] inputs that mise sets in the environment of this project's Compose commands, each in the variable its `env` names. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.services">services</a></code> | <code>string[]</code> | services to manage; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.skip">skip</a></code> | <code>boolean</code> | leave this entry out, even if a lower config declares it: mise does nothing to what it names. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.state">state</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeState">MiseTomlSchemaBootstrapComposeState</a></code> | running (compose up), stopped (compose stop, keeping containers and data), or absent (compose down). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.sudo">sudo</a></code> | <code>boolean</code> | run every Compose and engine command through sudo, for a project on the system Docker daemon. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.timeout">timeout</a></code> | <code>number</code> | Compose shutdown timeout in seconds. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.wait">wait</a></code> | <code>boolean</code> | pass --wait to compose up, so it waits for services to be running and healthy. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapCompose.property.waitTimeout">waitTimeout</a></code> | <code>number</code> | wait timeout in seconds. |

---

##### `buildValue`<sup>Optional</sup> <a name="buildValue" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.buildValue"></a>

```typescript
public readonly buildValue: MiseTomlSchemaBootstrapComposeBuild;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapComposeBuild">MiseTomlSchemaBootstrapComposeBuild</a>

auto lets Compose decide, always passes --build, never passes --no-build.

---

##### `command`<sup>Optional</sup> <a name="command" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.command"></a>

```typescript
public readonly command: string[];
```

- *Type:* string[]

standalone Compose command.

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.dependsOn"></a>

```typescript
public readonly dependsOn: string[];
```

- *Type:* string[]

bootstrap resource dependencies.

---

##### `downImages`<sup>Optional</sup> <a name="downImages" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.downImages"></a>

```typescript
public readonly downImages: MiseTomlSchemaBootstrapComposeDownImages;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapComposeDownImages">MiseTomlSchemaBootstrapComposeDownImages</a>

images compose down removes, passed as --rmi.

---

##### `downVolumes`<sup>Optional</sup> <a name="downVolumes" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.downVolumes"></a>

```typescript
public readonly downVolumes: boolean;
```

- *Type:* boolean

pass --volumes to compose down, removing the project's volumes.

---

##### `engineCommand`<sup>Optional</sup> <a name="engineCommand" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.engineCommand"></a>

```typescript
public readonly engineCommand: string[];
```

- *Type:* string[]

container engine command.

---

##### `envFiles`<sup>Optional</sup> <a name="envFiles" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.envFiles"></a>

```typescript
public readonly envFiles: string[];
```

- *Type:* string[]

environment file paths relative to project_dir unless absolute.

---

##### `files`<sup>Optional</sup> <a name="files" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.files"></a>

```typescript
public readonly files: string[];
```

- *Type:* string[]

Compose file paths relative to project_dir unless absolute.

---

##### `oneshot`<sup>Optional</sup> <a name="oneshot" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.oneshot"></a>

```typescript
public readonly oneshot: string[];
```

- *Type:* string[]

services that run once and count as converged after exiting with code 0;

when services is set, they must be listed there too

---

##### `profiles`<sup>Optional</sup> <a name="profiles" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.profiles"></a>

```typescript
public readonly profiles: string[];
```

- *Type:* string[]

Compose profiles to enable, passed with --profile.

---

##### `projectDir`<sup>Optional</sup> <a name="projectDir" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.projectDir"></a>

```typescript
public readonly projectDir: string;
```

- *Type:* string

absolute directory containing the Compose project.

---

##### `projectName`<sup>Optional</sup> <a name="projectName" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.projectName"></a>

```typescript
public readonly projectName: string;
```

- *Type:* string

optional Compose project name.

---

##### `pull`<sup>Optional</sup> <a name="pull" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.pull"></a>

```typescript
public readonly pull: MiseTomlSchemaBootstrapComposePull;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapComposePull">MiseTomlSchemaBootstrapComposePull</a>

image pull policy passed to compose up as --pull.

---

##### `recreate`<sup>Optional</sup> <a name="recreate" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.recreate"></a>

```typescript
public readonly recreate: MiseTomlSchemaBootstrapComposeRecreate;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapComposeRecreate">MiseTomlSchemaBootstrapComposeRecreate</a>

auto lets Compose decide, always passes --force-recreate, never passes --no-recreate.

---

##### `removeOrphans`<sup>Optional</sup> <a name="removeOrphans" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.removeOrphans"></a>

```typescript
public readonly removeOrphans: boolean;
```

- *Type:* boolean

remove containers for services that are no longer in the Compose model.

---

##### `renewAnonymousVolumes`<sup>Optional</sup> <a name="renewAnonymousVolumes" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.renewAnonymousVolumes"></a>

```typescript
public readonly renewAnonymousVolumes: boolean;
```

- *Type:* boolean

pass --renew-anon-volumes to compose up, recreating anonymous volumes.

---

##### `secrets`<sup>Optional</sup> <a name="secrets" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.secrets"></a>

```typescript
public readonly secrets: string[];
```

- *Type:* string[]

names of [bootstrap.secrets] inputs that mise sets in the environment of this project's Compose commands, each in the variable its `env` names.

---

##### `services`<sup>Optional</sup> <a name="services" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.services"></a>

```typescript
public readonly services: string[];
```

- *Type:* string[]

services to manage;

defaults to every service the files and profiles enable

---

##### `skip`<sup>Optional</sup> <a name="skip" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.skip"></a>

```typescript
public readonly skip: boolean;
```

- *Type:* boolean

leave this entry out, even if a lower config declares it: mise does nothing to what it names.

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.state"></a>

```typescript
public readonly state: MiseTomlSchemaBootstrapComposeState;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapComposeState">MiseTomlSchemaBootstrapComposeState</a>

running (compose up), stopped (compose stop, keeping containers and data), or absent (compose down).

---

##### `sudo`<sup>Optional</sup> <a name="sudo" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.sudo"></a>

```typescript
public readonly sudo: boolean;
```

- *Type:* boolean

run every Compose and engine command through sudo, for a project on the system Docker daemon.

---

##### `timeout`<sup>Optional</sup> <a name="timeout" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.timeout"></a>

```typescript
public readonly timeout: number;
```

- *Type:* number

Compose shutdown timeout in seconds.

---

##### `wait`<sup>Optional</sup> <a name="wait" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.wait"></a>

```typescript
public readonly wait: boolean;
```

- *Type:* boolean

pass --wait to compose up, so it waits for services to be running and healthy.

---

##### `waitTimeout`<sup>Optional</sup> <a name="waitTimeout" id="mise-projen.MiseTomlSchemaBootstrapCompose.property.waitTimeout"></a>

```typescript
public readonly waitTimeout: number;
```

- *Type:* number

wait timeout in seconds.

---

### MiseTomlSchemaBootstrapDirectories <a name="MiseTomlSchemaBootstrapDirectories" id="mise-projen.MiseTomlSchemaBootstrapDirectories"></a>

directory whose owner, group, and mode mise manages, keyed by an absolute or ~/ target path.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapDirectories.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapDirectories } from 'mise-projen'

const miseTomlSchemaBootstrapDirectories: MiseTomlSchemaBootstrapDirectories = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.acl">acl</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapDirectoriesAcl">MiseTomlSchemaBootstrapDirectoriesAcl</a>}</code> | Windows only: every account that may access the directory and what is inside it, by name or SID, with "read", "modify", or "full"; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.group">group</a></code> | <code>string</code> | group that should own the directory; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.mode">mode</a></code> | <code>string</code> | octal permissions such as "0755"; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.notify">notify</a></code> | <code>string[]</code> | system services declared in [bootstrap.services] to reload or restart when mise changes this directory. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.onChange">onChange</a></code> | <code>any</code> | command or commands to run after mise changes this directory; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.os">os</a></code> | <code>string[]</code> | OS or OS/arch selectors; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.owner">owner</a></code> | <code>string</code> | user that should own the directory; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.permissions">permissions</a></code> | <code>string</code> | the same as mode, under the name [dotfiles] uses; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.phase">phase</a></code> | <code><a href="#mise-projen.BootstrapFilePhase">BootstrapFilePhase</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.recursive">recursive</a></code> | <code>boolean</code> | with state = "absent", delete the directory and everything in it. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.replace">replace</a></code> | <code>boolean</code> | replace a path of another type at the target, such as a file. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.skip">skip</a></code> | <code>boolean</code> | leave this entry out, even if a lower config declares it: mise does nothing to what it names. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectories.property.state">state</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectoriesState">MiseTomlSchemaBootstrapDirectoriesState</a></code> | present creates the directory with any missing parents; |

---

##### `acl`<sup>Optional</sup> <a name="acl" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.acl"></a>

```typescript
public readonly acl: {[ key: string ]: MiseTomlSchemaBootstrapDirectoriesAcl};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapDirectoriesAcl">MiseTomlSchemaBootstrapDirectoriesAcl</a>}

Windows only: every account that may access the directory and what is inside it, by name or SID, with "read", "modify", or "full";

no other account gets access and nothing is inherited from the parent directory. Left as it is when unset, and a new directory inherits its access

---

##### `group`<sup>Optional</sup> <a name="group" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.group"></a>

```typescript
public readonly group: string;
```

- *Type:* string

group that should own the directory;

left as it is when unset, and parents mise creates get the system defaults. Not for Windows: use acl

---

##### `mode`<sup>Optional</sup> <a name="mode" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.mode"></a>

```typescript
public readonly mode: string;
```

- *Type:* string

octal permissions such as "0755";

defaults to "0755". Not for Windows: use acl

---

##### `notify`<sup>Optional</sup> <a name="notify" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.notify"></a>

```typescript
public readonly notify: string[];
```

- *Type:* string[]

system services declared in [bootstrap.services] to reload or restart when mise changes this directory.

---

##### `onChange`<sup>Optional</sup> <a name="onChange" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.onChange"></a>

```typescript
public readonly onChange: any;
```

- *Type:* any

command or commands to run after mise changes this directory;

a command that has not succeeded runs again on the next apply

---

##### `os`<sup>Optional</sup> <a name="os" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.os"></a>

```typescript
public readonly os: string[];
```

- *Type:* string[]

OS or OS/arch selectors;

entries on other platforms are skipped

---

##### `owner`<sup>Optional</sup> <a name="owner" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.owner"></a>

```typescript
public readonly owner: string;
```

- *Type:* string

user that should own the directory;

left as it is when unset, and parents mise creates get the system defaults

---

##### `permissions`<sup>Optional</sup> <a name="permissions" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.permissions"></a>

```typescript
public readonly permissions: string;
```

- *Type:* string

the same as mode, under the name [dotfiles] uses;

set only one of the two

---

##### `phase`<sup>Optional</sup> <a name="phase" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.phase"></a>

```typescript
public readonly phase: BootstrapFilePhase;
```

- *Type:* <a href="#mise-projen.BootstrapFilePhase">BootstrapFilePhase</a>

---

##### `recursive`<sup>Optional</sup> <a name="recursive" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.recursive"></a>

```typescript
public readonly recursive: boolean;
```

- *Type:* boolean

with state = "absent", delete the directory and everything in it.

---

##### `replace`<sup>Optional</sup> <a name="replace" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.replace"></a>

```typescript
public readonly replace: boolean;
```

- *Type:* boolean

replace a path of another type at the target, such as a file.

---

##### `skip`<sup>Optional</sup> <a name="skip" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.skip"></a>

```typescript
public readonly skip: boolean;
```

- *Type:* boolean

leave this entry out, even if a lower config declares it: mise does nothing to what it names.

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.MiseTomlSchemaBootstrapDirectories.property.state"></a>

```typescript
public readonly state: MiseTomlSchemaBootstrapDirectoriesState;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapDirectoriesState">MiseTomlSchemaBootstrapDirectoriesState</a>

present creates the directory with any missing parents;

absent removes it, which must then be empty unless recursive is set

---

### MiseTomlSchemaBootstrapDnf <a name="MiseTomlSchemaBootstrapDnf" id="mise-projen.MiseTomlSchemaBootstrapDnf"></a>

dnf-specific bootstrap package config.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapDnf.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapDnf } from 'mise-projen'

const miseTomlSchemaBootstrapDnf: MiseTomlSchemaBootstrapDnf = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDnf.property.repos">repos</a></code> | <code>{[ key: string ]: <a href="#mise-projen.BootstrapDnfRepos">BootstrapDnfRepos</a>}</code> | *No description.* |

---

##### `repos`<sup>Optional</sup> <a name="repos" id="mise-projen.MiseTomlSchemaBootstrapDnf.property.repos"></a>

```typescript
public readonly repos: {[ key: string ]: BootstrapDnfRepos};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.BootstrapDnfRepos">BootstrapDnfRepos</a>}

---

### MiseTomlSchemaBootstrapFiles <a name="MiseTomlSchemaBootstrapFiles" id="mise-projen.MiseTomlSchemaBootstrapFiles"></a>

file whose content, owner, group, and mode mise manages, keyed by an absolute or ~/ target path.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapFiles.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapFiles } from 'mise-projen'

const miseTomlSchemaBootstrapFiles: MiseTomlSchemaBootstrapFiles = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.acl">acl</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapFilesAcl">MiseTomlSchemaBootstrapFilesAcl</a>}</code> | Windows only: every account that may access the file, by name or SID, with "read", "modify", or "full"; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.block">block</a></code> | <code>string</code> | block content kept between marker comments named by id, in a file mise does not own; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.content">content</a></code> | <code>string</code> | inline file content; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.group">group</a></code> | <code>string</code> | group that should own the file; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.id">id</a></code> | <code>string</code> | names the block's marker comments, as in "# >>> mise:<id> >>>"; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.mode">mode</a></code> | <code>string</code> | octal permissions such as "0640"; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.notify">notify</a></code> | <code>string[]</code> | system services declared in [bootstrap.services] to reload or restart when mise changes this file. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.onChange">onChange</a></code> | <code>any</code> | command or commands to run after mise changes this file; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.os">os</a></code> | <code>string[]</code> | OS or OS/arch selectors; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.owner">owner</a></code> | <code>string</code> | user that should own the file; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.permissions">permissions</a></code> | <code>string</code> | the same as mode, under the name [dotfiles] uses; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.phase">phase</a></code> | <code><a href="#mise-projen.BootstrapFilePhase">BootstrapFilePhase</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.removeEmpty">removeEmpty</a></code> | <code>boolean</code> | remove the target when the template renders to empty or whitespace-only content; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.replace">replace</a></code> | <code>boolean</code> | replace a path of another type at the target, such as an empty directory; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.skip">skip</a></code> | <code>boolean</code> | leave this entry out, even if a lower config declares it: mise does nothing to what it names. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.source">source</a></code> | <code>string</code> | file to copy the content from; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.state">state</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapFilesState">MiseTomlSchemaBootstrapFilesState</a></code> | present creates or updates the file; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFiles.property.template">template</a></code> | <code>boolean</code> | render source or content with mise's template engine; |

---

##### `acl`<sup>Optional</sup> <a name="acl" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.acl"></a>

```typescript
public readonly acl: {[ key: string ]: MiseTomlSchemaBootstrapFilesAcl};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapFilesAcl">MiseTomlSchemaBootstrapFilesAcl</a>}

Windows only: every account that may access the file, by name or SID, with "read", "modify", or "full";

no other account gets access and nothing is inherited from the parent directory. Left as it is when unset, and a new file inherits its access

---

##### `block`<sup>Optional</sup> <a name="block" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.block"></a>

```typescript
public readonly block: string;
```

- *Type:* string

block content kept between marker comments named by id, in a file mise does not own;

the rest of the file is left alone, a missing file is created with just the block, and the block is appended when its markers are absent. Cannot be combined with source or content, and needs id

---

##### `content`<sup>Optional</sup> <a name="content" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.content"></a>

```typescript
public readonly content: string;
```

- *Type:* string

inline file content;

cannot be combined with source

---

##### `group`<sup>Optional</sup> <a name="group" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.group"></a>

```typescript
public readonly group: string;
```

- *Type:* string

group that should own the file;

left as it is when unset. Not for Windows: use acl

---

##### `id`<sup>Optional</sup> <a name="id" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

names the block's marker comments, as in "# >>> mise:<id> >>>";

required with block

---

##### `mode`<sup>Optional</sup> <a name="mode" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.mode"></a>

```typescript
public readonly mode: string;
```

- *Type:* string

octal permissions such as "0640";

defaults to "0644" for a file with source or content, or one a block creates, otherwise left as it is. Not for Windows: use acl

---

##### `notify`<sup>Optional</sup> <a name="notify" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.notify"></a>

```typescript
public readonly notify: string[];
```

- *Type:* string[]

system services declared in [bootstrap.services] to reload or restart when mise changes this file.

---

##### `onChange`<sup>Optional</sup> <a name="onChange" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.onChange"></a>

```typescript
public readonly onChange: any;
```

- *Type:* any

command or commands to run after mise changes this file;

a command that has not succeeded runs again on the next apply

---

##### `os`<sup>Optional</sup> <a name="os" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.os"></a>

```typescript
public readonly os: string[];
```

- *Type:* string[]

OS or OS/arch selectors;

entries on other platforms are skipped

---

##### `owner`<sup>Optional</sup> <a name="owner" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.owner"></a>

```typescript
public readonly owner: string;
```

- *Type:* string

user that should own the file;

left as it is when unset

---

##### `permissions`<sup>Optional</sup> <a name="permissions" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.permissions"></a>

```typescript
public readonly permissions: string;
```

- *Type:* string

the same as mode, under the name [dotfiles] uses;

set only one of the two

---

##### `phase`<sup>Optional</sup> <a name="phase" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.phase"></a>

```typescript
public readonly phase: BootstrapFilePhase;
```

- *Type:* <a href="#mise-projen.BootstrapFilePhase">BootstrapFilePhase</a>

---

##### `removeEmpty`<sup>Optional</sup> <a name="removeEmpty" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.removeEmpty"></a>

```typescript
public readonly removeEmpty: boolean;
```

- *Type:* boolean

remove the target when the template renders to empty or whitespace-only content;

requires template = true

---

##### `replace`<sup>Optional</sup> <a name="replace" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.replace"></a>

```typescript
public readonly replace: boolean;
```

- *Type:* boolean

replace a path of another type at the target, such as an empty directory;

requires source or content

---

##### `skip`<sup>Optional</sup> <a name="skip" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.skip"></a>

```typescript
public readonly skip: boolean;
```

- *Type:* boolean

leave this entry out, even if a lower config declares it: mise does nothing to what it names.

---

##### `source`<sup>Optional</sup> <a name="source" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.source"></a>

```typescript
public readonly source: string;
```

- *Type:* string

file to copy the content from;

a relative path resolves from the declaring config's directory and ~/ from your home directory

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.state"></a>

```typescript
public readonly state: MiseTomlSchemaBootstrapFilesState;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapFilesState">MiseTomlSchemaBootstrapFilesState</a>

present creates or updates the file;

absent removes it whatever its content

---

##### `template`<sup>Optional</sup> <a name="template" id="mise-projen.MiseTomlSchemaBootstrapFiles.property.template"></a>

```typescript
public readonly template: boolean;
```

- *Type:* boolean

render source or content with mise's template engine;

without it, template syntax is written unchanged

---

### MiseTomlSchemaBootstrapGroups <a name="MiseTomlSchemaBootstrapGroups" id="mise-projen.MiseTomlSchemaBootstrapGroups"></a>

local group that bootstrap creates, updates, or removes.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapGroups.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapGroups } from 'mise-projen'

const miseTomlSchemaBootstrapGroups: MiseTomlSchemaBootstrapGroups = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapGroups.property.gid">gid</a></code> | <code>number</code> | numeric group ID; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapGroups.property.state">state</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapGroupsState">MiseTomlSchemaBootstrapGroupsState</a></code> | whether the group should exist. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapGroups.property.system">system</a></code> | <code>boolean</code> | create a system group; |

---

##### `gid`<sup>Optional</sup> <a name="gid" id="mise-projen.MiseTomlSchemaBootstrapGroups.property.gid"></a>

```typescript
public readonly gid: number;
```

- *Type:* number

numeric group ID;

required to create a group on macOS, not on Windows

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.MiseTomlSchemaBootstrapGroups.property.state"></a>

```typescript
public readonly state: MiseTomlSchemaBootstrapGroupsState;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapGroupsState">MiseTomlSchemaBootstrapGroupsState</a>

whether the group should exist.

---

##### `system`<sup>Optional</sup> <a name="system" id="mise-projen.MiseTomlSchemaBootstrapGroups.property.system"></a>

```typescript
public readonly system: boolean;
```

- *Type:* boolean

create a system group;

Linux only

---

### MiseTomlSchemaBootstrapLinux <a name="MiseTomlSchemaBootstrapLinux" id="mise-projen.MiseTomlSchemaBootstrapLinux"></a>

Linux-specific bootstrap config.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapLinux.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapLinux } from 'mise-projen'

const miseTomlSchemaBootstrapLinux: MiseTomlSchemaBootstrapLinux = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinux.property.firewall">firewall</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewall">MiseTomlSchemaBootstrapLinuxFirewall</a></code> | Linux host firewall policy and rules managed with `mise bootstrap firewall`. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinux.property.systemd">systemd</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemd">MiseTomlSchemaBootstrapLinuxSystemd</a></code> | systemd user service and timer bootstrap config. |

---

##### `firewall`<sup>Optional</sup> <a name="firewall" id="mise-projen.MiseTomlSchemaBootstrapLinux.property.firewall"></a>

```typescript
public readonly firewall: MiseTomlSchemaBootstrapLinuxFirewall;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewall">MiseTomlSchemaBootstrapLinuxFirewall</a>

Linux host firewall policy and rules managed with `mise bootstrap firewall`.

---

##### `systemd`<sup>Optional</sup> <a name="systemd" id="mise-projen.MiseTomlSchemaBootstrapLinux.property.systemd"></a>

```typescript
public readonly systemd: MiseTomlSchemaBootstrapLinuxSystemd;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemd">MiseTomlSchemaBootstrapLinuxSystemd</a>

systemd user service and timer bootstrap config.

---

### MiseTomlSchemaBootstrapLinuxFirewall <a name="MiseTomlSchemaBootstrapLinuxFirewall" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewall"></a>

Linux host firewall policy and rules managed with `mise bootstrap firewall`.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapLinuxFirewall } from 'mise-projen'

const miseTomlSchemaBootstrapLinuxFirewall: MiseTomlSchemaBootstrapLinuxFirewall = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.allowLockout">allowLockout</a></code> | <code>boolean</code> | allow default-deny or reject over SSH without a rule covering the connected peer. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.backend">backend</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallBackend">MiseTomlSchemaBootstrapLinuxFirewallBackend</a></code> | firewall backend; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.defaultIncoming">defaultIncoming</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming">MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming</a></code> | default action for incoming traffic. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.defaultOutgoing">defaultOutgoing</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing">MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing</a></code> | default action for outgoing traffic. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.exclusive">exclusive</a></code> | <code>boolean</code> | treat the declared rules as the complete owned ruleset; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.rules">rules</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules">MiseTomlSchemaBootstrapLinuxFirewallRules</a>[]</code> | named firewall rules reconciled without deleting undeclared managed rules. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.state">state</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallState">MiseTomlSchemaBootstrapLinuxFirewallState</a></code> | desired lifecycle of mise-managed firewall state. |

---

##### `allowLockout`<sup>Optional</sup> <a name="allowLockout" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.allowLockout"></a>

```typescript
public readonly allowLockout: boolean;
```

- *Type:* boolean

allow default-deny or reject over SSH without a rule covering the connected peer.

---

##### `backend`<sup>Optional</sup> <a name="backend" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.backend"></a>

```typescript
public readonly backend: MiseTomlSchemaBootstrapLinuxFirewallBackend;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallBackend">MiseTomlSchemaBootstrapLinuxFirewallBackend</a>

firewall backend;

auto reuses managed or active host infrastructure

---

##### `defaultIncoming`<sup>Optional</sup> <a name="defaultIncoming" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.defaultIncoming"></a>

```typescript
public readonly defaultIncoming: MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming">MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming</a>

default action for incoming traffic.

---

##### `defaultOutgoing`<sup>Optional</sup> <a name="defaultOutgoing" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.defaultOutgoing"></a>

```typescript
public readonly defaultOutgoing: MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing">MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing</a>

default action for outgoing traffic.

---

##### `exclusive`<sup>Optional</sup> <a name="exclusive" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.exclusive"></a>

```typescript
public readonly exclusive: boolean;
```

- *Type:* boolean

treat the declared rules as the complete owned ruleset;

UFW reset also removes unrelated UFW rules

---

##### `rules`<sup>Optional</sup> <a name="rules" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.rules"></a>

```typescript
public readonly rules: MiseTomlSchemaBootstrapLinuxFirewallRules[];
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules">MiseTomlSchemaBootstrapLinuxFirewallRules</a>[]

named firewall rules reconciled without deleting undeclared managed rules.

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewall.property.state"></a>

```typescript
public readonly state: MiseTomlSchemaBootstrapLinuxFirewallState;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallState">MiseTomlSchemaBootstrapLinuxFirewallState</a>

desired lifecycle of mise-managed firewall state.

---

### MiseTomlSchemaBootstrapLinuxFirewallRules <a name="MiseTomlSchemaBootstrapLinuxFirewallRules" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules"></a>

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapLinuxFirewallRules } from 'mise-projen'

const miseTomlSchemaBootstrapLinuxFirewallRules: MiseTomlSchemaBootstrapLinuxFirewallRules = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.name">name</a></code> | <code>string</code> | stable managed rule identifier. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.action">action</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesAction">MiseTomlSchemaBootstrapLinuxFirewallRulesAction</a></code> | what to do with matching traffic; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.destination">destination</a></code> | <code>string</code> | destination IPv4 or IPv6 CIDR network. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.direction">direction</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesDirection">MiseTomlSchemaBootstrapLinuxFirewallRulesDirection</a></code> | traffic direction the rule matches. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.interface">interface</a></code> | <code>string</code> | network interface (nftables and UFW only). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.port">port</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesPort">MiseTomlSchemaBootstrapLinuxFirewallRulesPort</a></code> | single port number or inclusive range. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.protocol">protocol</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol">MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol</a></code> | protocol to match; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.source">source</a></code> | <code>string</code> | source IPv4 or IPv6 CIDR network. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.state">state</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesState">MiseTomlSchemaBootstrapLinuxFirewallRulesState</a></code> | present adds the rule; |

---

##### `name`<sup>Required</sup> <a name="name" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

stable managed rule identifier.

---

##### `action`<sup>Optional</sup> <a name="action" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.action"></a>

```typescript
public readonly action: MiseTomlSchemaBootstrapLinuxFirewallRulesAction;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesAction">MiseTomlSchemaBootstrapLinuxFirewallRulesAction</a>

what to do with matching traffic;

limit needs incoming TCP and is not available on firewalld

---

##### `destination`<sup>Optional</sup> <a name="destination" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.destination"></a>

```typescript
public readonly destination: string;
```

- *Type:* string

destination IPv4 or IPv6 CIDR network.

---

##### `direction`<sup>Optional</sup> <a name="direction" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.direction"></a>

```typescript
public readonly direction: MiseTomlSchemaBootstrapLinuxFirewallRulesDirection;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesDirection">MiseTomlSchemaBootstrapLinuxFirewallRulesDirection</a>

traffic direction the rule matches.

---

##### `interface`<sup>Optional</sup> <a name="interface" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.interface"></a>

```typescript
public readonly interface: string;
```

- *Type:* string

network interface (nftables and UFW only).

---

##### `port`<sup>Optional</sup> <a name="port" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.port"></a>

```typescript
public readonly port: MiseTomlSchemaBootstrapLinuxFirewallRulesPort;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesPort">MiseTomlSchemaBootstrapLinuxFirewallRulesPort</a>

single port number or inclusive range.

---

##### `protocol`<sup>Optional</sup> <a name="protocol" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.protocol"></a>

```typescript
public readonly protocol: MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol">MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol</a>

protocol to match;

any when unset, and UFW supports only tcp and udp

---

##### `source`<sup>Optional</sup> <a name="source" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.source"></a>

```typescript
public readonly source: string;
```

- *Type:* string

source IPv4 or IPv6 CIDR network.

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRules.property.state"></a>

```typescript
public readonly state: MiseTomlSchemaBootstrapLinuxFirewallRulesState;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesState">MiseTomlSchemaBootstrapLinuxFirewallRulesState</a>

present adds the rule;

absent removes a rule mise added earlier

---

### MiseTomlSchemaBootstrapLinuxSystemd <a name="MiseTomlSchemaBootstrapLinuxSystemd" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemd"></a>

systemd user service and timer bootstrap config.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemd.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapLinuxSystemd } from 'mise-projen'

const miseTomlSchemaBootstrapLinuxSystemd: MiseTomlSchemaBootstrapLinuxSystemd = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemd.property.units">units</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits">MiseTomlSchemaBootstrapLinuxSystemdUnits</a>}</code> | systemd user services and timers to write and start with `mise bootstrap linux systemd-units apply`. |

---

##### `units`<sup>Optional</sup> <a name="units" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemd.property.units"></a>

```typescript
public readonly units: {[ key: string ]: MiseTomlSchemaBootstrapLinuxSystemdUnits};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits">MiseTomlSchemaBootstrapLinuxSystemdUnits</a>}

systemd user services and timers to write and start with `mise bootstrap linux systemd-units apply`.

---

### MiseTomlSchemaBootstrapLinuxSystemdUnits <a name="MiseTomlSchemaBootstrapLinuxSystemdUnits" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits"></a>

systemd user unit written to ~/.config/systemd/user/dev.mise.<name>.service, or .timer when it sets a timer key.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapLinuxSystemdUnits } from 'mise-projen'

const miseTomlSchemaBootstrapLinuxSystemdUnits: MiseTomlSchemaBootstrapLinuxSystemdUnits = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.accuracySec">accuracySec</a></code> | <code>string</code> | write AccuracySec in the [Timer] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.after">after</a></code> | <code>string[]</code> | write After dependencies in the [Unit] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.before">before</a></code> | <code>string[]</code> | write Before ordering in the [Unit] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.bindsTo">bindsTo</a></code> | <code>string[]</code> | write BindsTo dependencies in the [Unit] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.conflicts">conflicts</a></code> | <code>string[]</code> | write Conflicts dependencies in the [Unit] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.description">description</a></code> | <code>string</code> | write Description in the [Unit] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.environment">environment</a></code> | <code>{[ key: string ]: string}</code> | environment variables for Environment entries. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.environmentFile">environmentFile</a></code> | <code>string[]</code> | write one EnvironmentFile entry per path in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.execStart">execStart</a></code> | <code>string</code> | write ExecStart in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.execStartPost">execStartPost</a></code> | <code>string[]</code> | write one ExecStartPost entry per command in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.execStartPre">execStartPre</a></code> | <code>string[]</code> | write one ExecStartPre entry per command in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.execStop">execStop</a></code> | <code>string</code> | write ExecStop in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.execStopPost">execStopPost</a></code> | <code>string[]</code> | write one ExecStopPost entry per command in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.nice">nice</a></code> | <code>number</code> | write Nice in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.noNewPrivileges">noNewPrivileges</a></code> | <code>boolean</code> | write NoNewPrivileges in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.onBootSec">onBootSec</a></code> | <code>string</code> | write OnBootSec in the [Timer] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.onCalendar">onCalendar</a></code> | <code>string</code> | write OnCalendar in the [Timer] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.onUnitActiveSec">onUnitActiveSec</a></code> | <code>string</code> | write OnUnitActiveSec in the [Timer] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.onUnitInactiveSec">onUnitInactiveSec</a></code> | <code>string</code> | write OnUnitInactiveSec in the [Timer] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.partOf">partOf</a></code> | <code>string[]</code> | write PartOf dependencies in the [Unit] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.persistent">persistent</a></code> | <code>boolean</code> | write Persistent in the [Timer] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.privateTmp">privateTmp</a></code> | <code>boolean</code> | write PrivateTmp in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.randomizedDelaySec">randomizedDelaySec</a></code> | <code>string</code> | write RandomizedDelaySec in the [Timer] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.remainAfterExit">remainAfterExit</a></code> | <code>boolean</code> | write RemainAfterExit in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.requires">requires</a></code> | <code>string[]</code> | write Requires dependencies in the [Unit] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.restart">restart</a></code> | <code>string</code> | write Restart in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.restartSec">restartSec</a></code> | <code>string</code> | write RestartSec in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.restartWhen">restartWhen</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen">MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen</a></code> | hold a restart or stop of the active unit until a check passes; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.skip">skip</a></code> | <code>boolean</code> | leave this entry out, even if a lower config declares it: mise does nothing to what it names. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.standardError">standardError</a></code> | <code>string</code> | write StandardError in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.standardOutput">standardOutput</a></code> | <code>string</code> | write StandardOutput in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.start">start</a></code> | <code>boolean</code> | restart the unit after writing it; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.state">state</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsState">MiseTomlSchemaBootstrapLinuxSystemdUnitsState</a></code> | present writes and manages the unit; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.timeoutStartSec">timeoutStartSec</a></code> | <code>string</code> | write TimeoutStartSec in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.timeoutStopSec">timeoutStopSec</a></code> | <code>string</code> | write TimeoutStopSec in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.type">type</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType">MiseTomlSchemaBootstrapLinuxSystemdUnitsType</a></code> | write Type in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.umask">umask</a></code> | <code>string</code> | write UMask in the [Service] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.unit">unit</a></code> | <code>string</code> | write Unit in the [Timer] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.wantedBy">wantedBy</a></code> | <code>string[]</code> | write WantedBy entries in the [Install] section and enable the unit; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.wants">wants</a></code> | <code>string[]</code> | write Wants dependencies in the [Unit] section. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.workingDirectory">workingDirectory</a></code> | <code>string</code> | write WorkingDirectory in the [Service] section. |

---

##### `accuracySec`<sup>Optional</sup> <a name="accuracySec" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.accuracySec"></a>

```typescript
public readonly accuracySec: string;
```

- *Type:* string

write AccuracySec in the [Timer] section.

---

##### `after`<sup>Optional</sup> <a name="after" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.after"></a>

```typescript
public readonly after: string[];
```

- *Type:* string[]

write After dependencies in the [Unit] section.

---

##### `before`<sup>Optional</sup> <a name="before" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.before"></a>

```typescript
public readonly before: string[];
```

- *Type:* string[]

write Before ordering in the [Unit] section.

---

##### `bindsTo`<sup>Optional</sup> <a name="bindsTo" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.bindsTo"></a>

```typescript
public readonly bindsTo: string[];
```

- *Type:* string[]

write BindsTo dependencies in the [Unit] section.

---

##### `conflicts`<sup>Optional</sup> <a name="conflicts" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.conflicts"></a>

```typescript
public readonly conflicts: string[];
```

- *Type:* string[]

write Conflicts dependencies in the [Unit] section.

---

##### `description`<sup>Optional</sup> <a name="description" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.description"></a>

```typescript
public readonly description: string;
```

- *Type:* string

write Description in the [Unit] section.

---

##### `environment`<sup>Optional</sup> <a name="environment" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.environment"></a>

```typescript
public readonly environment: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

environment variables for Environment entries.

---

##### `environmentFile`<sup>Optional</sup> <a name="environmentFile" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.environmentFile"></a>

```typescript
public readonly environmentFile: string[];
```

- *Type:* string[]

write one EnvironmentFile entry per path in the [Service] section.

---

##### `execStart`<sup>Optional</sup> <a name="execStart" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.execStart"></a>

```typescript
public readonly execStart: string;
```

- *Type:* string

write ExecStart in the [Service] section.

---

##### `execStartPost`<sup>Optional</sup> <a name="execStartPost" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.execStartPost"></a>

```typescript
public readonly execStartPost: string[];
```

- *Type:* string[]

write one ExecStartPost entry per command in the [Service] section.

---

##### `execStartPre`<sup>Optional</sup> <a name="execStartPre" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.execStartPre"></a>

```typescript
public readonly execStartPre: string[];
```

- *Type:* string[]

write one ExecStartPre entry per command in the [Service] section.

---

##### `execStop`<sup>Optional</sup> <a name="execStop" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.execStop"></a>

```typescript
public readonly execStop: string;
```

- *Type:* string

write ExecStop in the [Service] section.

---

##### `execStopPost`<sup>Optional</sup> <a name="execStopPost" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.execStopPost"></a>

```typescript
public readonly execStopPost: string[];
```

- *Type:* string[]

write one ExecStopPost entry per command in the [Service] section.

---

##### `nice`<sup>Optional</sup> <a name="nice" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.nice"></a>

```typescript
public readonly nice: number;
```

- *Type:* number

write Nice in the [Service] section.

---

##### `noNewPrivileges`<sup>Optional</sup> <a name="noNewPrivileges" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.noNewPrivileges"></a>

```typescript
public readonly noNewPrivileges: boolean;
```

- *Type:* boolean

write NoNewPrivileges in the [Service] section.

---

##### `onBootSec`<sup>Optional</sup> <a name="onBootSec" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.onBootSec"></a>

```typescript
public readonly onBootSec: string;
```

- *Type:* string

write OnBootSec in the [Timer] section.

---

##### `onCalendar`<sup>Optional</sup> <a name="onCalendar" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.onCalendar"></a>

```typescript
public readonly onCalendar: string;
```

- *Type:* string

write OnCalendar in the [Timer] section.

---

##### `onUnitActiveSec`<sup>Optional</sup> <a name="onUnitActiveSec" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.onUnitActiveSec"></a>

```typescript
public readonly onUnitActiveSec: string;
```

- *Type:* string

write OnUnitActiveSec in the [Timer] section.

---

##### `onUnitInactiveSec`<sup>Optional</sup> <a name="onUnitInactiveSec" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.onUnitInactiveSec"></a>

```typescript
public readonly onUnitInactiveSec: string;
```

- *Type:* string

write OnUnitInactiveSec in the [Timer] section.

---

##### `partOf`<sup>Optional</sup> <a name="partOf" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.partOf"></a>

```typescript
public readonly partOf: string[];
```

- *Type:* string[]

write PartOf dependencies in the [Unit] section.

---

##### `persistent`<sup>Optional</sup> <a name="persistent" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.persistent"></a>

```typescript
public readonly persistent: boolean;
```

- *Type:* boolean

write Persistent in the [Timer] section.

---

##### `privateTmp`<sup>Optional</sup> <a name="privateTmp" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.privateTmp"></a>

```typescript
public readonly privateTmp: boolean;
```

- *Type:* boolean

write PrivateTmp in the [Service] section.

---

##### `randomizedDelaySec`<sup>Optional</sup> <a name="randomizedDelaySec" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.randomizedDelaySec"></a>

```typescript
public readonly randomizedDelaySec: string;
```

- *Type:* string

write RandomizedDelaySec in the [Timer] section.

---

##### `remainAfterExit`<sup>Optional</sup> <a name="remainAfterExit" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.remainAfterExit"></a>

```typescript
public readonly remainAfterExit: boolean;
```

- *Type:* boolean

write RemainAfterExit in the [Service] section.

---

##### `requires`<sup>Optional</sup> <a name="requires" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.requires"></a>

```typescript
public readonly requires: string[];
```

- *Type:* string[]

write Requires dependencies in the [Unit] section.

---

##### `restart`<sup>Optional</sup> <a name="restart" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.restart"></a>

```typescript
public readonly restart: string;
```

- *Type:* string

write Restart in the [Service] section.

---

##### `restartSec`<sup>Optional</sup> <a name="restartSec" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.restartSec"></a>

```typescript
public readonly restartSec: string;
```

- *Type:* string

write RestartSec in the [Service] section.

---

##### `restartWhen`<sup>Optional</sup> <a name="restartWhen" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.restartWhen"></a>

```typescript
public readonly restartWhen: MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen">MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen</a>

hold a restart or stop of the active unit until a check passes;

services only

---

##### `skip`<sup>Optional</sup> <a name="skip" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.skip"></a>

```typescript
public readonly skip: boolean;
```

- *Type:* boolean

leave this entry out, even if a lower config declares it: mise does nothing to what it names.

---

##### `standardError`<sup>Optional</sup> <a name="standardError" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.standardError"></a>

```typescript
public readonly standardError: string;
```

- *Type:* string

write StandardError in the [Service] section.

---

##### `standardOutput`<sup>Optional</sup> <a name="standardOutput" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.standardOutput"></a>

```typescript
public readonly standardOutput: string;
```

- *Type:* string

write StandardOutput in the [Service] section.

---

##### `start`<sup>Optional</sup> <a name="start" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.start"></a>

```typescript
public readonly start: boolean;
```

- *Type:* boolean

restart the unit after writing it;

when false, stop the unit after writing it

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.state"></a>

```typescript
public readonly state: MiseTomlSchemaBootstrapLinuxSystemdUnitsState;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsState">MiseTomlSchemaBootstrapLinuxSystemdUnitsState</a>

present writes and manages the unit;

absent stops, disables, and removes both dev.mise.<name>.service and dev.mise.<name>.timer

---

##### `timeoutStartSec`<sup>Optional</sup> <a name="timeoutStartSec" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.timeoutStartSec"></a>

```typescript
public readonly timeoutStartSec: string;
```

- *Type:* string

write TimeoutStartSec in the [Service] section.

---

##### `timeoutStopSec`<sup>Optional</sup> <a name="timeoutStopSec" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.timeoutStopSec"></a>

```typescript
public readonly timeoutStopSec: string;
```

- *Type:* string

write TimeoutStopSec in the [Service] section.

---

##### `type`<sup>Optional</sup> <a name="type" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.type"></a>

```typescript
public readonly type: MiseTomlSchemaBootstrapLinuxSystemdUnitsType;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType">MiseTomlSchemaBootstrapLinuxSystemdUnitsType</a>

write Type in the [Service] section.

---

##### `umask`<sup>Optional</sup> <a name="umask" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.umask"></a>

```typescript
public readonly umask: string;
```

- *Type:* string

write UMask in the [Service] section.

---

##### `unit`<sup>Optional</sup> <a name="unit" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.unit"></a>

```typescript
public readonly unit: string;
```

- *Type:* string

write Unit in the [Timer] section.

---

##### `wantedBy`<sup>Optional</sup> <a name="wantedBy" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.wantedBy"></a>

```typescript
public readonly wantedBy: string[];
```

- *Type:* string[]

write WantedBy entries in the [Install] section and enable the unit;

an empty array disables previous enablement

---

##### `wants`<sup>Optional</sup> <a name="wants" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.wants"></a>

```typescript
public readonly wants: string[];
```

- *Type:* string[]

write Wants dependencies in the [Unit] section.

---

##### `workingDirectory`<sup>Optional</sup> <a name="workingDirectory" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnits.property.workingDirectory"></a>

```typescript
public readonly workingDirectory: string;
```

- *Type:* string

write WorkingDirectory in the [Service] section.

---

### MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen <a name="MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen"></a>

hold a restart or stop of the active unit until a check passes;

services only

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen } from 'mise-projen'

const miseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen: MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen.property.run">run</a></code> | <code>string</code> | shell command that exits 0 when the service may be restarted; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen.property.interval">interval</a></code> | <code>string</code> | how long to wait between checks, such as "10s". |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen.property.onTimeout">onTimeout</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout">MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout</a></code> | what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen.property.timeout">timeout</a></code> | <code>string</code> | how long to keep running the check before giving up, such as "15m". |

---

##### `run`<sup>Required</sup> <a name="run" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen.property.run"></a>

```typescript
public readonly run: string;
```

- *Type:* string

shell command that exits 0 when the service may be restarted;

run with `sh -c` (`cmd /C` on Windows) as the user who runs mise

---

##### `interval`<sup>Optional</sup> <a name="interval" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen.property.interval"></a>

```typescript
public readonly interval: string;
```

- *Type:* string

how long to wait between checks, such as "10s".

---

##### `onTimeout`<sup>Optional</sup> <a name="onTimeout" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen.property.onTimeout"></a>

```typescript
public readonly onTimeout: MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout">MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout</a>

what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending.

---

##### `timeout`<sup>Optional</sup> <a name="timeout" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhen.property.timeout"></a>

```typescript
public readonly timeout: string;
```

- *Type:* string

how long to keep running the check before giving up, such as "15m".

---

### MiseTomlSchemaBootstrapMacos <a name="MiseTomlSchemaBootstrapMacos" id="mise-projen.MiseTomlSchemaBootstrapMacos"></a>

macOS-specific bootstrap config.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapMacos.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapMacos } from 'mise-projen'

const miseTomlSchemaBootstrapMacos: MiseTomlSchemaBootstrapMacos = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacos.property.commandLineTools">commandLineTools</a></code> | <code>boolean</code> | install the Xcode Command Line Tools (git, clang) with softwareupdate when they are missing, before system packages; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacos.property.defaults">defaults</a></code> | <code>{[ key: string ]: {[ key: string ]: any}}</code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacos.property.defaultsEntries">defaultsEntries</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries">MiseTomlSchemaBootstrapMacosDefaultsEntries</a>[]</code> | deprecated: use [[bootstrap.settings.macos.defaults_entries]]. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacos.property.dock">dock</a></code> | <code><a href="#mise-projen.BootstrapMacosDock">BootstrapMacosDock</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacos.property.finder">finder</a></code> | <code><a href="#mise-projen.BootstrapMacosFinder">BootstrapMacosFinder</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacos.property.firewall">firewall</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewall">MiseTomlSchemaBootstrapMacosFirewall</a></code> | macOS Application Firewall settings and per-application rules managed with `mise bootstrap firewall`. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacos.property.keyboard">keyboard</a></code> | <code><a href="#mise-projen.BootstrapMacosKeyboard">BootstrapMacosKeyboard</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacos.property.launchd">launchd</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchd">MiseTomlSchemaBootstrapMacosLaunchd</a></code> | macOS launchd bootstrap config. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacos.property.loginItems">loginItems</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLoginItems">MiseTomlSchemaBootstrapMacosLoginItems</a></code> | deprecated: use [bootstrap.settings.macos.login_items]. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacos.property.trackpad">trackpad</a></code> | <code><a href="#mise-projen.BootstrapMacosTrackpad">BootstrapMacosTrackpad</a></code> | *No description.* |

---

##### `commandLineTools`<sup>Optional</sup> <a name="commandLineTools" id="mise-projen.MiseTomlSchemaBootstrapMacos.property.commandLineTools"></a>

```typescript
public readonly commandLineTools: boolean;
```

- *Type:* boolean

install the Xcode Command Line Tools (git, clang) with softwareupdate when they are missing, before system packages;

works without a GUI, unlike `xcode-select --install`

---

##### `defaults`<sup>Optional</sup> <a name="defaults" id="mise-projen.MiseTomlSchemaBootstrapMacos.property.defaults"></a>

```typescript
public readonly defaults: {[ key: string ]: {[ key: string ]: any}};
```

- *Type:* {[ key: string ]: {[ key: string ]: any}}

---

##### `defaultsEntries`<sup>Optional</sup> <a name="defaultsEntries" id="mise-projen.MiseTomlSchemaBootstrapMacos.property.defaultsEntries"></a>

```typescript
public readonly defaultsEntries: MiseTomlSchemaBootstrapMacosDefaultsEntries[];
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries">MiseTomlSchemaBootstrapMacosDefaultsEntries</a>[]

deprecated: use [[bootstrap.settings.macos.defaults_entries]].

---

##### `dock`<sup>Optional</sup> <a name="dock" id="mise-projen.MiseTomlSchemaBootstrapMacos.property.dock"></a>

```typescript
public readonly dock: BootstrapMacosDock;
```

- *Type:* <a href="#mise-projen.BootstrapMacosDock">BootstrapMacosDock</a>

---

##### `finder`<sup>Optional</sup> <a name="finder" id="mise-projen.MiseTomlSchemaBootstrapMacos.property.finder"></a>

```typescript
public readonly finder: BootstrapMacosFinder;
```

- *Type:* <a href="#mise-projen.BootstrapMacosFinder">BootstrapMacosFinder</a>

---

##### `firewall`<sup>Optional</sup> <a name="firewall" id="mise-projen.MiseTomlSchemaBootstrapMacos.property.firewall"></a>

```typescript
public readonly firewall: MiseTomlSchemaBootstrapMacosFirewall;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewall">MiseTomlSchemaBootstrapMacosFirewall</a>

macOS Application Firewall settings and per-application rules managed with `mise bootstrap firewall`.

---

##### `keyboard`<sup>Optional</sup> <a name="keyboard" id="mise-projen.MiseTomlSchemaBootstrapMacos.property.keyboard"></a>

```typescript
public readonly keyboard: BootstrapMacosKeyboard;
```

- *Type:* <a href="#mise-projen.BootstrapMacosKeyboard">BootstrapMacosKeyboard</a>

---

##### `launchd`<sup>Optional</sup> <a name="launchd" id="mise-projen.MiseTomlSchemaBootstrapMacos.property.launchd"></a>

```typescript
public readonly launchd: MiseTomlSchemaBootstrapMacosLaunchd;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchd">MiseTomlSchemaBootstrapMacosLaunchd</a>

macOS launchd bootstrap config.

---

##### `loginItems`<sup>Optional</sup> <a name="loginItems" id="mise-projen.MiseTomlSchemaBootstrapMacos.property.loginItems"></a>

```typescript
public readonly loginItems: MiseTomlSchemaBootstrapMacosLoginItems;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLoginItems">MiseTomlSchemaBootstrapMacosLoginItems</a>

deprecated: use [bootstrap.settings.macos.login_items].

---

##### `trackpad`<sup>Optional</sup> <a name="trackpad" id="mise-projen.MiseTomlSchemaBootstrapMacos.property.trackpad"></a>

```typescript
public readonly trackpad: BootstrapMacosTrackpad;
```

- *Type:* <a href="#mise-projen.BootstrapMacosTrackpad">BootstrapMacosTrackpad</a>

---

### MiseTomlSchemaBootstrapMacosDefaultsEntries <a name="MiseTomlSchemaBootstrapMacosDefaultsEntries" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries"></a>

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapMacosDefaultsEntries } from 'mise-projen'

const miseTomlSchemaBootstrapMacosDefaultsEntries: MiseTomlSchemaBootstrapMacosDefaultsEntries = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.domain">domain</a></code> | <code>string</code> | preferences domain, such as "com.apple.dock" or "NSGlobalDomain"; -g and -globalDomain mean NSGlobalDomain. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.key">key</a></code> | <code>string</code> | preference key within the domain. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.value">value</a></code> | <code>any</code> | desired value, written with the matching property list type; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.host">host</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesHost">MiseTomlSchemaBootstrapMacosDefaultsEntriesHost</a></code> | any writes the preference for every host; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.path">path</a></code> | <code>string[]</code> | Dictionary keys below the preference key; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.scope">scope</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesScope">MiseTomlSchemaBootstrapMacosDefaultsEntriesScope</a></code> | user writes the preference of the user running bootstrap; |

---

##### `domain`<sup>Required</sup> <a name="domain" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.domain"></a>

```typescript
public readonly domain: string;
```

- *Type:* string

preferences domain, such as "com.apple.dock" or "NSGlobalDomain"; -g and -globalDomain mean NSGlobalDomain.

---

##### `key`<sup>Required</sup> <a name="key" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.key"></a>

```typescript
public readonly key: string;
```

- *Type:* string

preference key within the domain.

---

##### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.value"></a>

```typescript
public readonly value: any;
```

- *Type:* any

desired value, written with the matching property list type;

replaces the selected value in full

---

##### `host`<sup>Optional</sup> <a name="host" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.host"></a>

```typescript
public readonly host: MiseTomlSchemaBootstrapMacosDefaultsEntriesHost;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesHost">MiseTomlSchemaBootstrapMacosDefaultsEntriesHost</a>

any writes the preference for every host;

current writes it for this machine only, like defaults -currentHost

---

##### `path`<sup>Optional</sup> <a name="path" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.path"></a>

```typescript
public readonly path: string[];
```

- *Type:* string[]

Dictionary keys below the preference key;

omitted to replace the whole value

---

##### `scope`<sup>Optional</sup> <a name="scope" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntries.property.scope"></a>

```typescript
public readonly scope: MiseTomlSchemaBootstrapMacosDefaultsEntriesScope;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesScope">MiseTomlSchemaBootstrapMacosDefaultsEntriesScope</a>

user writes the preference of the user running bootstrap;

system writes the machine-wide preference in /Library/Preferences that every user reads, with sudo

---

### MiseTomlSchemaBootstrapMacosFirewall <a name="MiseTomlSchemaBootstrapMacosFirewall" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewall"></a>

macOS Application Firewall settings and per-application rules managed with `mise bootstrap firewall`.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewall.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapMacosFirewall } from 'mise-projen'

const miseTomlSchemaBootstrapMacosFirewall: MiseTomlSchemaBootstrapMacosFirewall = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.allowLockout">allowLockout</a></code> | <code>boolean</code> | apply settings that block incoming SSH over an SSH session. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.allowSigned">allowSigned</a></code> | <code>boolean</code> | automatically allow built-in signed software to receive incoming connections; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.allowSignedDownloaded">allowSignedDownloaded</a></code> | <code>boolean</code> | automatically allow downloaded signed software to receive incoming connections; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.apps">apps</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewallApps">MiseTomlSchemaBootstrapMacosFirewallApps</a>}</code> | applications keyed by absolute path (~/ is the user's home): allow, block, or absent to remove from the firewall's list; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.blockAll">blockAll</a></code> | <code>boolean</code> | block all incoming connections except basic internet services such as DHCP and Bonjour; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.state">state</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewallState">MiseTomlSchemaBootstrapMacosFirewallState</a></code> | turn the Application Firewall on or off. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.stealthMode">stealthMode</a></code> | <code>boolean</code> | stealth mode: do not answer ping or connection attempts to closed ports; |

---

##### `allowLockout`<sup>Optional</sup> <a name="allowLockout" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.allowLockout"></a>

```typescript
public readonly allowLockout: boolean;
```

- *Type:* boolean

apply settings that block incoming SSH over an SSH session.

---

##### `allowSigned`<sup>Optional</sup> <a name="allowSigned" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.allowSigned"></a>

```typescript
public readonly allowSigned: boolean;
```

- *Type:* boolean

automatically allow built-in signed software to receive incoming connections;

unset leaves it as it is

---

##### `allowSignedDownloaded`<sup>Optional</sup> <a name="allowSignedDownloaded" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.allowSignedDownloaded"></a>

```typescript
public readonly allowSignedDownloaded: boolean;
```

- *Type:* boolean

automatically allow downloaded signed software to receive incoming connections;

unset leaves it as it is

---

##### `apps`<sup>Optional</sup> <a name="apps" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.apps"></a>

```typescript
public readonly apps: {[ key: string ]: MiseTomlSchemaBootstrapMacosFirewallApps};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewallApps">MiseTomlSchemaBootstrapMacosFirewallApps</a>}

applications keyed by absolute path (~/ is the user's home): allow, block, or absent to remove from the firewall's list;

applications not listed are left alone

---

##### `blockAll`<sup>Optional</sup> <a name="blockAll" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.blockAll"></a>

```typescript
public readonly blockAll: boolean;
```

- *Type:* boolean

block all incoming connections except basic internet services such as DHCP and Bonjour;

this also blocks sharing services such as Remote Login (SSH); unset leaves it as it is

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.state"></a>

```typescript
public readonly state: MiseTomlSchemaBootstrapMacosFirewallState;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewallState">MiseTomlSchemaBootstrapMacosFirewallState</a>

turn the Application Firewall on or off.

---

##### `stealthMode`<sup>Optional</sup> <a name="stealthMode" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewall.property.stealthMode"></a>

```typescript
public readonly stealthMode: boolean;
```

- *Type:* boolean

stealth mode: do not answer ping or connection attempts to closed ports;

unset leaves it as it is

---

### MiseTomlSchemaBootstrapMacosLaunchd <a name="MiseTomlSchemaBootstrapMacosLaunchd" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchd"></a>

macOS launchd bootstrap config.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchd.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapMacosLaunchd } from 'mise-projen'

const miseTomlSchemaBootstrapMacosLaunchd: MiseTomlSchemaBootstrapMacosLaunchd = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchd.property.agents">agents</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents">MiseTomlSchemaBootstrapMacosLaunchdAgents</a>}</code> | macOS user LaunchAgents to write and load with `mise bootstrap macos launchd-agents apply`. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchd.property.daemons">daemons</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons">MiseTomlSchemaBootstrapMacosLaunchdDaemons</a>}</code> | macOS system LaunchDaemons to write and load with `mise bootstrap macos launchd-daemons apply`. |

---

##### `agents`<sup>Optional</sup> <a name="agents" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchd.property.agents"></a>

```typescript
public readonly agents: {[ key: string ]: MiseTomlSchemaBootstrapMacosLaunchdAgents};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents">MiseTomlSchemaBootstrapMacosLaunchdAgents</a>}

macOS user LaunchAgents to write and load with `mise bootstrap macos launchd-agents apply`.

---

##### `daemons`<sup>Optional</sup> <a name="daemons" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchd.property.daemons"></a>

```typescript
public readonly daemons: {[ key: string ]: MiseTomlSchemaBootstrapMacosLaunchdDaemons};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons">MiseTomlSchemaBootstrapMacosLaunchdDaemons</a>}

macOS system LaunchDaemons to write and load with `mise bootstrap macos launchd-daemons apply`.

---

### MiseTomlSchemaBootstrapMacosLaunchdAgents <a name="MiseTomlSchemaBootstrapMacosLaunchdAgents" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents"></a>

macOS LaunchAgent written to ~/Library/LaunchAgents/dev.mise.<name>.plist and loaded for the current user.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapMacosLaunchdAgents } from 'mise-projen'

const miseTomlSchemaBootstrapMacosLaunchdAgents: MiseTomlSchemaBootstrapMacosLaunchdAgents = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.abandonProcessGroup">abandonProcessGroup</a></code> | <code>boolean</code> | write AbandonProcessGroup, so processes the job started in the background keep running after it exits instead of being killed with its process group. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.args">args</a></code> | <code>string[]</code> | additional ProgramArguments entries. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.environment">environment</a></code> | <code>{[ key: string ]: string}</code> | environment variables for EnvironmentVariables. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.hardResourceLimits">hardResourceLimits</a></code> | <code><a href="#mise-projen.LaunchdResourceLimits">LaunchdResourceLimits</a></code> | write HardResourceLimits, the ceilings the program cannot raise its soft limits above. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.keepAlive">keepAlive</a></code> | <code>boolean</code> | write KeepAlive. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.keepAliveCrashed">keepAliveCrashed</a></code> | <code>boolean</code> | write KeepAlive = { Crashed = true }, so launchd relaunches the job only after a crash signal such as SIGSEGV or SIGABRT, not after an exit with an error; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.keepAliveOnFailure">keepAliveOnFailure</a></code> | <code>boolean</code> | write KeepAlive = { SuccessfulExit = false }, so launchd relaunches the job only after a failure; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.keepAlivePathState">keepAlivePathState</a></code> | <code>{[ key: string ]: boolean}</code> | write KeepAlive = { PathState = { ... } }, keyed by absolute path (`~` and `~/` are expanded): `true` keeps the job running while the path exists, `false` while it does not; cannot be combined with keep_alive. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.kickstart">kickstart</a></code> | <code>boolean</code> | run `launchctl kickstart` after loading the job. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.launchEvents">launchEvents</a></code> | <code>{[ key: string ]: {[ key: string ]: {[ key: string ]: any}}}</code> | write LaunchEvents, keyed by event stream, then event name, with launchd's case-sensitive property names. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.lowPriorityIo">lowPriorityIo</a></code> | <code>boolean</code> | write LowPriorityIO, so the job's disk I/O is throttled like background work without lowering its CPU priority. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.nice">nice</a></code> | <code>number</code> | write Nice, the niceness of the process, from -20 to 20. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.processType">processType</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType">MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType</a></code> | write ProcessType, the scheduling band launchd runs the job in. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.program">program</a></code> | <code>string</code> | program path for ProgramArguments[0]. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.queueDirectories">queueDirectories</a></code> | <code>string[]</code> | write QueueDirectories (absolute paths; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.restartWhen">restartWhen</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen">MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen</a></code> | hold a reload of the loaded job until a check passes. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.runAtLoad">runAtLoad</a></code> | <code>boolean</code> | write RunAtLoad. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.skip">skip</a></code> | <code>boolean</code> | leave this entry out, even if a lower config declares it: mise does nothing to what it names. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.softResourceLimits">softResourceLimits</a></code> | <code><a href="#mise-projen.LaunchdResourceLimits">LaunchdResourceLimits</a></code> | write SoftResourceLimits, the resource limits the program starts with and may raise up to the hard limits. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.startCalendarInterval">startCalendarInterval</a></code> | <code><a href="#mise-projen.LaunchdCalendarInterval">LaunchdCalendarInterval</a>[]</code> | write one or more StartCalendarInterval schedules. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.startInterval">startInterval</a></code> | <code>number</code> | write StartInterval in seconds. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.startOnMount">startOnMount</a></code> | <code>boolean</code> | write StartOnMount, so launchd starts the job every time a filesystem is mounted. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.stderrPath">stderrPath</a></code> | <code>string</code> | write StandardErrorPath. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.stdoutPath">stdoutPath</a></code> | <code>string</code> | write StandardOutPath. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.throttleInterval">throttleInterval</a></code> | <code>number</code> | write ThrottleInterval in seconds. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.workingDirectory">workingDirectory</a></code> | <code>string</code> | write WorkingDirectory. |

---

##### `abandonProcessGroup`<sup>Optional</sup> <a name="abandonProcessGroup" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.abandonProcessGroup"></a>

```typescript
public readonly abandonProcessGroup: boolean;
```

- *Type:* boolean

write AbandonProcessGroup, so processes the job started in the background keep running after it exits instead of being killed with its process group.

---

##### `args`<sup>Optional</sup> <a name="args" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.args"></a>

```typescript
public readonly args: string[];
```

- *Type:* string[]

additional ProgramArguments entries.

---

##### `environment`<sup>Optional</sup> <a name="environment" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.environment"></a>

```typescript
public readonly environment: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

environment variables for EnvironmentVariables.

---

##### `hardResourceLimits`<sup>Optional</sup> <a name="hardResourceLimits" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.hardResourceLimits"></a>

```typescript
public readonly hardResourceLimits: LaunchdResourceLimits;
```

- *Type:* <a href="#mise-projen.LaunchdResourceLimits">LaunchdResourceLimits</a>

write HardResourceLimits, the ceilings the program cannot raise its soft limits above.

---

##### `keepAlive`<sup>Optional</sup> <a name="keepAlive" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.keepAlive"></a>

```typescript
public readonly keepAlive: boolean;
```

- *Type:* boolean

write KeepAlive.

---

##### `keepAliveCrashed`<sup>Optional</sup> <a name="keepAliveCrashed" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.keepAliveCrashed"></a>

```typescript
public readonly keepAliveCrashed: boolean;
```

- *Type:* boolean

write KeepAlive = { Crashed = true }, so launchd relaunches the job only after a crash signal such as SIGSEGV or SIGABRT, not after an exit with an error;

cannot be combined with keep_alive

---

##### `keepAliveOnFailure`<sup>Optional</sup> <a name="keepAliveOnFailure" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.keepAliveOnFailure"></a>

```typescript
public readonly keepAliveOnFailure: boolean;
```

- *Type:* boolean

write KeepAlive = { SuccessfulExit = false }, so launchd relaunches the job only after a failure;

cannot be combined with keep_alive

---

##### `keepAlivePathState`<sup>Optional</sup> <a name="keepAlivePathState" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.keepAlivePathState"></a>

```typescript
public readonly keepAlivePathState: {[ key: string ]: boolean};
```

- *Type:* {[ key: string ]: boolean}

write KeepAlive = { PathState = { ... } }, keyed by absolute path (`~` and `~/` are expanded): `true` keeps the job running while the path exists, `false` while it does not; cannot be combined with keep_alive.

---

##### `kickstart`<sup>Optional</sup> <a name="kickstart" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.kickstart"></a>

```typescript
public readonly kickstart: boolean;
```

- *Type:* boolean

run `launchctl kickstart` after loading the job.

---

##### `launchEvents`<sup>Optional</sup> <a name="launchEvents" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.launchEvents"></a>

```typescript
public readonly launchEvents: {[ key: string ]: {[ key: string ]: {[ key: string ]: any}}};
```

- *Type:* {[ key: string ]: {[ key: string ]: {[ key: string ]: any}}}

write LaunchEvents, keyed by event stream, then event name, with launchd's case-sensitive property names.

---

##### `lowPriorityIo`<sup>Optional</sup> <a name="lowPriorityIo" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.lowPriorityIo"></a>

```typescript
public readonly lowPriorityIo: boolean;
```

- *Type:* boolean

write LowPriorityIO, so the job's disk I/O is throttled like background work without lowering its CPU priority.

---

##### `nice`<sup>Optional</sup> <a name="nice" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.nice"></a>

```typescript
public readonly nice: number;
```

- *Type:* number

write Nice, the niceness of the process, from -20 to 20.

---

##### `processType`<sup>Optional</sup> <a name="processType" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.processType"></a>

```typescript
public readonly processType: MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType">MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType</a>

write ProcessType, the scheduling band launchd runs the job in.

---

##### `program`<sup>Optional</sup> <a name="program" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.program"></a>

```typescript
public readonly program: string;
```

- *Type:* string

program path for ProgramArguments[0].

---

##### `queueDirectories`<sup>Optional</sup> <a name="queueDirectories" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.queueDirectories"></a>

```typescript
public readonly queueDirectories: string[];
```

- *Type:* string[]

write QueueDirectories (absolute paths;

`~` and `~/` are expanded)

---

##### `restartWhen`<sup>Optional</sup> <a name="restartWhen" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.restartWhen"></a>

```typescript
public readonly restartWhen: MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen">MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen</a>

hold a reload of the loaded job until a check passes.

---

##### `runAtLoad`<sup>Optional</sup> <a name="runAtLoad" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.runAtLoad"></a>

```typescript
public readonly runAtLoad: boolean;
```

- *Type:* boolean

write RunAtLoad.

---

##### `skip`<sup>Optional</sup> <a name="skip" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.skip"></a>

```typescript
public readonly skip: boolean;
```

- *Type:* boolean

leave this entry out, even if a lower config declares it: mise does nothing to what it names.

---

##### `softResourceLimits`<sup>Optional</sup> <a name="softResourceLimits" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.softResourceLimits"></a>

```typescript
public readonly softResourceLimits: LaunchdResourceLimits;
```

- *Type:* <a href="#mise-projen.LaunchdResourceLimits">LaunchdResourceLimits</a>

write SoftResourceLimits, the resource limits the program starts with and may raise up to the hard limits.

---

##### `startCalendarInterval`<sup>Optional</sup> <a name="startCalendarInterval" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.startCalendarInterval"></a>

```typescript
public readonly startCalendarInterval: LaunchdCalendarInterval[];
```

- *Type:* <a href="#mise-projen.LaunchdCalendarInterval">LaunchdCalendarInterval</a>[]

write one or more StartCalendarInterval schedules.

---

##### `startInterval`<sup>Optional</sup> <a name="startInterval" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.startInterval"></a>

```typescript
public readonly startInterval: number;
```

- *Type:* number

write StartInterval in seconds.

---

##### `startOnMount`<sup>Optional</sup> <a name="startOnMount" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.startOnMount"></a>

```typescript
public readonly startOnMount: boolean;
```

- *Type:* boolean

write StartOnMount, so launchd starts the job every time a filesystem is mounted.

---

##### `stderrPath`<sup>Optional</sup> <a name="stderrPath" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.stderrPath"></a>

```typescript
public readonly stderrPath: string;
```

- *Type:* string

write StandardErrorPath.

---

##### `stdoutPath`<sup>Optional</sup> <a name="stdoutPath" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.stdoutPath"></a>

```typescript
public readonly stdoutPath: string;
```

- *Type:* string

write StandardOutPath.

---

##### `throttleInterval`<sup>Optional</sup> <a name="throttleInterval" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.throttleInterval"></a>

```typescript
public readonly throttleInterval: number;
```

- *Type:* number

write ThrottleInterval in seconds.

---

##### `workingDirectory`<sup>Optional</sup> <a name="workingDirectory" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgents.property.workingDirectory"></a>

```typescript
public readonly workingDirectory: string;
```

- *Type:* string

write WorkingDirectory.

---

### MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen <a name="MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen"></a>

hold a reload of the loaded job until a check passes.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen } from 'mise-projen'

const miseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen: MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen.property.run">run</a></code> | <code>string</code> | shell command that exits 0 when the service may be restarted; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen.property.interval">interval</a></code> | <code>string</code> | how long to wait between checks, such as "10s". |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen.property.onTimeout">onTimeout</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout">MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout</a></code> | what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen.property.timeout">timeout</a></code> | <code>string</code> | how long to keep running the check before giving up, such as "15m". |

---

##### `run`<sup>Required</sup> <a name="run" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen.property.run"></a>

```typescript
public readonly run: string;
```

- *Type:* string

shell command that exits 0 when the service may be restarted;

run with `sh -c` (`cmd /C` on Windows) as the user who runs mise

---

##### `interval`<sup>Optional</sup> <a name="interval" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen.property.interval"></a>

```typescript
public readonly interval: string;
```

- *Type:* string

how long to wait between checks, such as "10s".

---

##### `onTimeout`<sup>Optional</sup> <a name="onTimeout" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen.property.onTimeout"></a>

```typescript
public readonly onTimeout: MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout">MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout</a>

what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending.

---

##### `timeout`<sup>Optional</sup> <a name="timeout" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhen.property.timeout"></a>

```typescript
public readonly timeout: string;
```

- *Type:* string

how long to keep running the check before giving up, such as "15m".

---

### MiseTomlSchemaBootstrapMacosLaunchdDaemons <a name="MiseTomlSchemaBootstrapMacosLaunchdDaemons" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons"></a>

macOS LaunchDaemon written to /Library/LaunchDaemons/dev.mise.<name>.plist (root:wheel, 0644) and loaded into the system domain; it runs at boot without a login.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapMacosLaunchdDaemons } from 'mise-projen'

const miseTomlSchemaBootstrapMacosLaunchdDaemons: MiseTomlSchemaBootstrapMacosLaunchdDaemons = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.abandonProcessGroup">abandonProcessGroup</a></code> | <code>boolean</code> | write AbandonProcessGroup, so processes the job started in the background keep running after it exits instead of being killed with its process group. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.args">args</a></code> | <code>string[]</code> | additional ProgramArguments entries. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.environment">environment</a></code> | <code>{[ key: string ]: string}</code> | environment variables for EnvironmentVariables. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.group">group</a></code> | <code>string</code> | write GroupName, the group the daemon runs as; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.hardResourceLimits">hardResourceLimits</a></code> | <code><a href="#mise-projen.LaunchdResourceLimits">LaunchdResourceLimits</a></code> | write HardResourceLimits, the ceilings the program cannot raise its soft limits above. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.keepAlive">keepAlive</a></code> | <code>boolean</code> | write KeepAlive. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.keepAliveCrashed">keepAliveCrashed</a></code> | <code>boolean</code> | write KeepAlive = { Crashed = true }, so launchd relaunches the job only after a crash signal such as SIGSEGV or SIGABRT, not after an exit with an error; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.keepAliveOnFailure">keepAliveOnFailure</a></code> | <code>boolean</code> | write KeepAlive = { SuccessfulExit = false }, so launchd relaunches the job only after a failure; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.keepAlivePathState">keepAlivePathState</a></code> | <code>{[ key: string ]: boolean}</code> | write KeepAlive = { PathState = { ... } }, keyed by absolute path (`~` is not expanded for a daemon): `true` keeps the job running while the path exists, `false` while it does not; cannot be combined with keep_alive. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.kickstart">kickstart</a></code> | <code>boolean</code> | run `launchctl kickstart` after loading the job. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.launchEvents">launchEvents</a></code> | <code>{[ key: string ]: {[ key: string ]: {[ key: string ]: any}}}</code> | write LaunchEvents, keyed by event stream, then event name, with launchd's case-sensitive property names. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.lowPriorityIo">lowPriorityIo</a></code> | <code>boolean</code> | write LowPriorityIO, so the job's disk I/O is throttled like background work without lowering its CPU priority. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.nice">nice</a></code> | <code>number</code> | write Nice, the niceness of the process, from -20 to 20. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.processType">processType</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType">MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType</a></code> | write ProcessType, the scheduling band launchd runs the job in. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.program">program</a></code> | <code>string</code> | program path for ProgramArguments[0]. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.queueDirectories">queueDirectories</a></code> | <code>string[]</code> | write QueueDirectories (absolute paths; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.requiresPaths">requiresPaths</a></code> | <code>string[]</code> | absolute paths that must all exist before mise installs and loads the daemon; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.restartWhen">restartWhen</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen">MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen</a></code> | hold a reload of the loaded job until a check passes. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.runAtLoad">runAtLoad</a></code> | <code>boolean</code> | write RunAtLoad. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.skip">skip</a></code> | <code>boolean</code> | leave this entry out, even if a lower config declares it: mise does nothing to what it names. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.softResourceLimits">softResourceLimits</a></code> | <code><a href="#mise-projen.LaunchdResourceLimits">LaunchdResourceLimits</a></code> | write SoftResourceLimits, the resource limits the program starts with and may raise up to the hard limits. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.startCalendarInterval">startCalendarInterval</a></code> | <code><a href="#mise-projen.LaunchdCalendarInterval">LaunchdCalendarInterval</a>[]</code> | write one or more StartCalendarInterval schedules. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.startInterval">startInterval</a></code> | <code>number</code> | write StartInterval in seconds. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.startOnMount">startOnMount</a></code> | <code>boolean</code> | write StartOnMount, so launchd starts the job every time a filesystem is mounted. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.stderrPath">stderrPath</a></code> | <code>string</code> | write StandardErrorPath. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.stdoutPath">stdoutPath</a></code> | <code>string</code> | write StandardOutPath. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.throttleInterval">throttleInterval</a></code> | <code>number</code> | write ThrottleInterval in seconds. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.user">user</a></code> | <code>string</code> | write UserName, the account the daemon runs as; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.workingDirectory">workingDirectory</a></code> | <code>string</code> | write WorkingDirectory. |

---

##### `abandonProcessGroup`<sup>Optional</sup> <a name="abandonProcessGroup" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.abandonProcessGroup"></a>

```typescript
public readonly abandonProcessGroup: boolean;
```

- *Type:* boolean

write AbandonProcessGroup, so processes the job started in the background keep running after it exits instead of being killed with its process group.

---

##### `args`<sup>Optional</sup> <a name="args" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.args"></a>

```typescript
public readonly args: string[];
```

- *Type:* string[]

additional ProgramArguments entries.

---

##### `environment`<sup>Optional</sup> <a name="environment" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.environment"></a>

```typescript
public readonly environment: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

environment variables for EnvironmentVariables.

---

##### `group`<sup>Optional</sup> <a name="group" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.group"></a>

```typescript
public readonly group: string;
```

- *Type:* string

write GroupName, the group the daemon runs as;

the user's primary group when unset

---

##### `hardResourceLimits`<sup>Optional</sup> <a name="hardResourceLimits" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.hardResourceLimits"></a>

```typescript
public readonly hardResourceLimits: LaunchdResourceLimits;
```

- *Type:* <a href="#mise-projen.LaunchdResourceLimits">LaunchdResourceLimits</a>

write HardResourceLimits, the ceilings the program cannot raise its soft limits above.

---

##### `keepAlive`<sup>Optional</sup> <a name="keepAlive" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.keepAlive"></a>

```typescript
public readonly keepAlive: boolean;
```

- *Type:* boolean

write KeepAlive.

---

##### `keepAliveCrashed`<sup>Optional</sup> <a name="keepAliveCrashed" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.keepAliveCrashed"></a>

```typescript
public readonly keepAliveCrashed: boolean;
```

- *Type:* boolean

write KeepAlive = { Crashed = true }, so launchd relaunches the job only after a crash signal such as SIGSEGV or SIGABRT, not after an exit with an error;

cannot be combined with keep_alive

---

##### `keepAliveOnFailure`<sup>Optional</sup> <a name="keepAliveOnFailure" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.keepAliveOnFailure"></a>

```typescript
public readonly keepAliveOnFailure: boolean;
```

- *Type:* boolean

write KeepAlive = { SuccessfulExit = false }, so launchd relaunches the job only after a failure;

cannot be combined with keep_alive

---

##### `keepAlivePathState`<sup>Optional</sup> <a name="keepAlivePathState" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.keepAlivePathState"></a>

```typescript
public readonly keepAlivePathState: {[ key: string ]: boolean};
```

- *Type:* {[ key: string ]: boolean}

write KeepAlive = { PathState = { ... } }, keyed by absolute path (`~` is not expanded for a daemon): `true` keeps the job running while the path exists, `false` while it does not; cannot be combined with keep_alive.

---

##### `kickstart`<sup>Optional</sup> <a name="kickstart" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.kickstart"></a>

```typescript
public readonly kickstart: boolean;
```

- *Type:* boolean

run `launchctl kickstart` after loading the job.

---

##### `launchEvents`<sup>Optional</sup> <a name="launchEvents" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.launchEvents"></a>

```typescript
public readonly launchEvents: {[ key: string ]: {[ key: string ]: {[ key: string ]: any}}};
```

- *Type:* {[ key: string ]: {[ key: string ]: {[ key: string ]: any}}}

write LaunchEvents, keyed by event stream, then event name, with launchd's case-sensitive property names.

---

##### `lowPriorityIo`<sup>Optional</sup> <a name="lowPriorityIo" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.lowPriorityIo"></a>

```typescript
public readonly lowPriorityIo: boolean;
```

- *Type:* boolean

write LowPriorityIO, so the job's disk I/O is throttled like background work without lowering its CPU priority.

---

##### `nice`<sup>Optional</sup> <a name="nice" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.nice"></a>

```typescript
public readonly nice: number;
```

- *Type:* number

write Nice, the niceness of the process, from -20 to 20.

---

##### `processType`<sup>Optional</sup> <a name="processType" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.processType"></a>

```typescript
public readonly processType: MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType">MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType</a>

write ProcessType, the scheduling band launchd runs the job in.

---

##### `program`<sup>Optional</sup> <a name="program" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.program"></a>

```typescript
public readonly program: string;
```

- *Type:* string

program path for ProgramArguments[0].

---

##### `queueDirectories`<sup>Optional</sup> <a name="queueDirectories" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.queueDirectories"></a>

```typescript
public readonly queueDirectories: string[];
```

- *Type:* string[]

write QueueDirectories (absolute paths;

`~` is not expanded for a daemon)

---

##### `requiresPaths`<sup>Optional</sup> <a name="requiresPaths" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.requiresPaths"></a>

```typescript
public readonly requiresPaths: string[];
```

- *Type:* string[]

absolute paths that must all exist before mise installs and loads the daemon;

until then it is reported as waiting and left alone, so a daemon whose program is not installed yet does not crash-loop

---

##### `restartWhen`<sup>Optional</sup> <a name="restartWhen" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.restartWhen"></a>

```typescript
public readonly restartWhen: MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen">MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen</a>

hold a reload of the loaded job until a check passes.

---

##### `runAtLoad`<sup>Optional</sup> <a name="runAtLoad" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.runAtLoad"></a>

```typescript
public readonly runAtLoad: boolean;
```

- *Type:* boolean

write RunAtLoad.

---

##### `skip`<sup>Optional</sup> <a name="skip" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.skip"></a>

```typescript
public readonly skip: boolean;
```

- *Type:* boolean

leave this entry out, even if a lower config declares it: mise does nothing to what it names.

---

##### `softResourceLimits`<sup>Optional</sup> <a name="softResourceLimits" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.softResourceLimits"></a>

```typescript
public readonly softResourceLimits: LaunchdResourceLimits;
```

- *Type:* <a href="#mise-projen.LaunchdResourceLimits">LaunchdResourceLimits</a>

write SoftResourceLimits, the resource limits the program starts with and may raise up to the hard limits.

---

##### `startCalendarInterval`<sup>Optional</sup> <a name="startCalendarInterval" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.startCalendarInterval"></a>

```typescript
public readonly startCalendarInterval: LaunchdCalendarInterval[];
```

- *Type:* <a href="#mise-projen.LaunchdCalendarInterval">LaunchdCalendarInterval</a>[]

write one or more StartCalendarInterval schedules.

---

##### `startInterval`<sup>Optional</sup> <a name="startInterval" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.startInterval"></a>

```typescript
public readonly startInterval: number;
```

- *Type:* number

write StartInterval in seconds.

---

##### `startOnMount`<sup>Optional</sup> <a name="startOnMount" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.startOnMount"></a>

```typescript
public readonly startOnMount: boolean;
```

- *Type:* boolean

write StartOnMount, so launchd starts the job every time a filesystem is mounted.

---

##### `stderrPath`<sup>Optional</sup> <a name="stderrPath" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.stderrPath"></a>

```typescript
public readonly stderrPath: string;
```

- *Type:* string

write StandardErrorPath.

---

##### `stdoutPath`<sup>Optional</sup> <a name="stdoutPath" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.stdoutPath"></a>

```typescript
public readonly stdoutPath: string;
```

- *Type:* string

write StandardOutPath.

---

##### `throttleInterval`<sup>Optional</sup> <a name="throttleInterval" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.throttleInterval"></a>

```typescript
public readonly throttleInterval: number;
```

- *Type:* number

write ThrottleInterval in seconds.

---

##### `user`<sup>Optional</sup> <a name="user" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.user"></a>

```typescript
public readonly user: string;
```

- *Type:* string

write UserName, the account the daemon runs as;

root when unset

---

##### `workingDirectory`<sup>Optional</sup> <a name="workingDirectory" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemons.property.workingDirectory"></a>

```typescript
public readonly workingDirectory: string;
```

- *Type:* string

write WorkingDirectory.

---

### MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen <a name="MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen"></a>

hold a reload of the loaded job until a check passes.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen } from 'mise-projen'

const miseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen: MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen.property.run">run</a></code> | <code>string</code> | shell command that exits 0 when the service may be restarted; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen.property.interval">interval</a></code> | <code>string</code> | how long to wait between checks, such as "10s". |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen.property.onTimeout">onTimeout</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout">MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout</a></code> | what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen.property.timeout">timeout</a></code> | <code>string</code> | how long to keep running the check before giving up, such as "15m". |

---

##### `run`<sup>Required</sup> <a name="run" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen.property.run"></a>

```typescript
public readonly run: string;
```

- *Type:* string

shell command that exits 0 when the service may be restarted;

run with `sh -c` (`cmd /C` on Windows) as the user who runs mise

---

##### `interval`<sup>Optional</sup> <a name="interval" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen.property.interval"></a>

```typescript
public readonly interval: string;
```

- *Type:* string

how long to wait between checks, such as "10s".

---

##### `onTimeout`<sup>Optional</sup> <a name="onTimeout" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen.property.onTimeout"></a>

```typescript
public readonly onTimeout: MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout">MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout</a>

what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending.

---

##### `timeout`<sup>Optional</sup> <a name="timeout" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhen.property.timeout"></a>

```typescript
public readonly timeout: string;
```

- *Type:* string

how long to keep running the check before giving up, such as "15m".

---

### MiseTomlSchemaBootstrapMacosLoginItems <a name="MiseTomlSchemaBootstrapMacosLoginItems" id="mise-projen.MiseTomlSchemaBootstrapMacosLoginItems"></a>

deprecated: use [bootstrap.settings.macos.login_items].

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapMacosLoginItems.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapMacosLoginItems } from 'mise-projen'

const miseTomlSchemaBootstrapMacosLoginItems: MiseTomlSchemaBootstrapMacosLoginItems = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLoginItems.property.apps">apps</a></code> | <code>string[]</code> | application bundles to open at login: absolute or `~/` paths ending in `.app`. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLoginItems.property.exclusive">exclusive</a></code> | <code>boolean</code> | also remove login items that are not declared (default: false, so apps that register themselves are left alone). |

---

##### `apps`<sup>Optional</sup> <a name="apps" id="mise-projen.MiseTomlSchemaBootstrapMacosLoginItems.property.apps"></a>

```typescript
public readonly apps: string[];
```

- *Type:* string[]

application bundles to open at login: absolute or `~/` paths ending in `.app`.

---

##### `exclusive`<sup>Optional</sup> <a name="exclusive" id="mise-projen.MiseTomlSchemaBootstrapMacosLoginItems.property.exclusive"></a>

```typescript
public readonly exclusive: boolean;
```

- *Type:* boolean

also remove login items that are not declared (default: false, so apps that register themselves are left alone).

---

### MiseTomlSchemaBootstrapRemote <a name="MiseTomlSchemaBootstrapRemote" id="mise-projen.MiseTomlSchemaBootstrapRemote"></a>

OpenSSH targets used by `mise bootstrap remote`.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRemote.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRemote } from 'mise-projen'

const miseTomlSchemaBootstrapRemote: MiseTomlSchemaBootstrapRemote = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.copyLink">copyLink</a></code> | <code>string[]</code> | source-relative symbolic links to dereference. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.copyLinks">copyLinks</a></code> | <code>boolean</code> | dereference every symbolic link in the source archive. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.exclude">exclude</a></code> | <code>string[]</code> | additional source archive exclusion patterns. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.forward">forward</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.secrets] inputs resolved on this machine and handed to each host's bootstrap, keyed by secret name. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.hooks">hooks</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHooks">MiseTomlSchemaBootstrapRemoteHooks</a></code> | commands `mise bootstrap remote` runs on this machine, not on the hosts: before and after the run, and before and after each host. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.hosts">hosts</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts">MiseTomlSchemaBootstrapRemoteHosts</a>}</code> | remote bootstrap inventory keyed by target name. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.installMise">installMise</a></code> | <code><a href="#mise-projen.BootstrapRemoteInstallMise">BootstrapRemoteInstallMise</a></code> | install the provisioned mise on inventory hosts instead of only staging it. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.miseEnv">miseEnv</a></code> | <code>string[]</code> | default ordered config environments loaded by remote bootstrap. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.rollout">rollout</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteRollout">MiseTomlSchemaBootstrapRemoteRollout</a></code> | apply to the selected hosts in batches, one host at a time by default, and stop the rollout when a host fails its apply or its health check. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.source">source</a></code> | <code>string</code> | local project directory sent to inventory hosts. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.sshConfig">sshConfig</a></code> | <code>string</code> | OpenSSH client config file passed with `-F`, read instead of `~/.ssh/config` and the system-wide file. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemote.property.vars">vars</a></code> | <code>any</code> | default values for `{{ bootstrap.host.vars }}` on the hosts declared in this file; a host's own `vars` replace them key by key. |

---

##### `copyLink`<sup>Optional</sup> <a name="copyLink" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.copyLink"></a>

```typescript
public readonly copyLink: string[];
```

- *Type:* string[]

source-relative symbolic links to dereference.

---

##### `copyLinks`<sup>Optional</sup> <a name="copyLinks" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.copyLinks"></a>

```typescript
public readonly copyLinks: boolean;
```

- *Type:* boolean

dereference every symbolic link in the source archive.

---

##### `exclude`<sup>Optional</sup> <a name="exclude" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.exclude"></a>

```typescript
public readonly exclude: string[];
```

- *Type:* string[]

additional source archive exclusion patterns.

---

##### `forward`<sup>Optional</sup> <a name="forward" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.forward"></a>

```typescript
public readonly forward: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.secrets] inputs resolved on this machine and handed to each host's bootstrap, keyed by secret name.

---

##### `hooks`<sup>Optional</sup> <a name="hooks" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.hooks"></a>

```typescript
public readonly hooks: MiseTomlSchemaBootstrapRemoteHooks;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHooks">MiseTomlSchemaBootstrapRemoteHooks</a>

commands `mise bootstrap remote` runs on this machine, not on the hosts: before and after the run, and before and after each host.

---

##### `hosts`<sup>Optional</sup> <a name="hosts" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.hosts"></a>

```typescript
public readonly hosts: {[ key: string ]: MiseTomlSchemaBootstrapRemoteHosts};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts">MiseTomlSchemaBootstrapRemoteHosts</a>}

remote bootstrap inventory keyed by target name.

---

##### `installMise`<sup>Optional</sup> <a name="installMise" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.installMise"></a>

```typescript
public readonly installMise: BootstrapRemoteInstallMise;
```

- *Type:* <a href="#mise-projen.BootstrapRemoteInstallMise">BootstrapRemoteInstallMise</a>

install the provisioned mise on inventory hosts instead of only staging it.

---

##### `miseEnv`<sup>Optional</sup> <a name="miseEnv" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.miseEnv"></a>

```typescript
public readonly miseEnv: string[];
```

- *Type:* string[]

default ordered config environments loaded by remote bootstrap.

---

##### `rollout`<sup>Optional</sup> <a name="rollout" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.rollout"></a>

```typescript
public readonly rollout: MiseTomlSchemaBootstrapRemoteRollout;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapRemoteRollout">MiseTomlSchemaBootstrapRemoteRollout</a>

apply to the selected hosts in batches, one host at a time by default, and stop the rollout when a host fails its apply or its health check.

---

##### `source`<sup>Optional</sup> <a name="source" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.source"></a>

```typescript
public readonly source: string;
```

- *Type:* string

local project directory sent to inventory hosts.

---

##### `sshConfig`<sup>Optional</sup> <a name="sshConfig" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.sshConfig"></a>

```typescript
public readonly sshConfig: string;
```

- *Type:* string

OpenSSH client config file passed with `-F`, read instead of `~/.ssh/config` and the system-wide file.

---

##### `vars`<sup>Optional</sup> <a name="vars" id="mise-projen.MiseTomlSchemaBootstrapRemote.property.vars"></a>

```typescript
public readonly vars: any;
```

- *Type:* any

default values for `{{ bootstrap.host.vars }}` on the hosts declared in this file; a host's own `vars` replace them key by key.

---

### MiseTomlSchemaBootstrapRemoteHooks <a name="MiseTomlSchemaBootstrapRemoteHooks" id="mise-projen.MiseTomlSchemaBootstrapRemoteHooks"></a>

commands `mise bootstrap remote` runs on this machine, not on the hosts: before and after the run, and before and after each host.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRemoteHooks.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRemoteHooks } from 'mise-projen'

const miseTomlSchemaBootstrapRemoteHooks: MiseTomlSchemaBootstrapRemoteHooks = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHooks.property.postHost">postHost</a></code> | <code>any</code> | runs after each host's apply, also when the apply failed; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHooks.property.postRun">postRun</a></code> | <code>any</code> | runs once, after every host has finished, also when the run failed or was interrupted; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHooks.property.preHost">preHost</a></code> | <code>any</code> | runs before each host's apply; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHooks.property.preRun">preRun</a></code> | <code>any</code> | runs once, before the first host starts; |

---

##### `postHost`<sup>Optional</sup> <a name="postHost" id="mise-projen.MiseTomlSchemaBootstrapRemoteHooks.property.postHost"></a>

```typescript
public readonly postHost: any;
```

- *Type:* any

runs after each host's apply, also when the apply failed;

`MISE_BOOTSTRAP_REMOTE_OUTCOME`
is `success` or `failure`

---

##### `postRun`<sup>Optional</sup> <a name="postRun" id="mise-projen.MiseTomlSchemaBootstrapRemoteHooks.property.postRun"></a>

```typescript
public readonly postRun: any;
```

- *Type:* any

runs once, after every host has finished, also when the run failed or was interrupted;

`MISE_BOOTSTRAP_REMOTE_OUTCOME` is `success` or `failure`

---

##### `preHost`<sup>Optional</sup> <a name="preHost" id="mise-projen.MiseTomlSchemaBootstrapRemoteHooks.property.preHost"></a>

```typescript
public readonly preHost: any;
```

- *Type:* any

runs before each host's apply;

when it fails, that host fails and is not applied

---

##### `preRun`<sup>Optional</sup> <a name="preRun" id="mise-projen.MiseTomlSchemaBootstrapRemoteHooks.property.preRun"></a>

```typescript
public readonly preRun: any;
```

- *Type:* any

runs once, before the first host starts;

when it fails, no host starts

---

### MiseTomlSchemaBootstrapRemoteHosts <a name="MiseTomlSchemaBootstrapRemoteHosts" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts"></a>

SSH target that `mise bootstrap remote` can bootstrap, selected by name or tag.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRemoteHosts } from 'mise-projen'

const miseTomlSchemaBootstrapRemoteHosts: MiseTomlSchemaBootstrapRemoteHosts = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.host">host</a></code> | <code>string</code> | SSH host name or address. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.bootstrapCommand">bootstrapCommand</a></code> | <code>string</code> | remote shell command that installs mise. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.copyLink">copyLink</a></code> | <code>string[]</code> | source-relative symbolic links to dereference for this host. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.copyLinks">copyLinks</a></code> | <code>boolean</code> | dereference every symbolic link in this host's source archive. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.exclude">exclude</a></code> | <code>string[]</code> | additional source archive exclusion patterns for this host. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.healthCheck">healthCheck</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck">MiseTomlSchemaBootstrapRemoteHostsHealthCheck</a></code> | health check for this host in a rolling apply, replacing `[bootstrap.remote.rollout] health_check`. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.identityFile">identityFile</a></code> | <code>string</code> | SSH identity file. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.installMise">installMise</a></code> | <code><a href="#mise-projen.BootstrapRemoteInstallMise">BootstrapRemoteInstallMise</a></code> | install the provisioned mise on this host instead of only staging it. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.miseBin">miseBin</a></code> | <code>string</code> | local mise executable to upload. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.miseEnv">miseEnv</a></code> | <code>string[]</code> | ordered config environments loaded by remote bootstrap. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.port">port</a></code> | <code>number</code> | SSH port. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.remoteMise">remoteMise</a></code> | <code>string</code> | existing mise executable name or path on the host. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.source">source</a></code> | <code>string</code> | host-specific local project directory to send. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.sshConfig">sshConfig</a></code> | <code>string</code> | OpenSSH client config file for this host, replacing `[bootstrap.remote] ssh_config`. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.sshOptions">sshOptions</a></code> | <code>string[]</code> | OpenSSH options passed with `-o`. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.tags">tags</a></code> | <code>string[]</code> | inventory selection tags. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.user">user</a></code> | <code>string</code> | SSH user. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.vars">vars</a></code> | <code>any</code> | values the host's bootstrap templates read as `{{ bootstrap.host.vars.<name> }}`; they are sent to the host, so do not put secrets here. |

---

##### `host`<sup>Required</sup> <a name="host" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.host"></a>

```typescript
public readonly host: string;
```

- *Type:* string

SSH host name or address.

---

##### `bootstrapCommand`<sup>Optional</sup> <a name="bootstrapCommand" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.bootstrapCommand"></a>

```typescript
public readonly bootstrapCommand: string;
```

- *Type:* string

remote shell command that installs mise.

---

##### `copyLink`<sup>Optional</sup> <a name="copyLink" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.copyLink"></a>

```typescript
public readonly copyLink: string[];
```

- *Type:* string[]

source-relative symbolic links to dereference for this host.

---

##### `copyLinks`<sup>Optional</sup> <a name="copyLinks" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.copyLinks"></a>

```typescript
public readonly copyLinks: boolean;
```

- *Type:* boolean

dereference every symbolic link in this host's source archive.

---

##### `exclude`<sup>Optional</sup> <a name="exclude" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.exclude"></a>

```typescript
public readonly exclude: string[];
```

- *Type:* string[]

additional source archive exclusion patterns for this host.

---

##### `healthCheck`<sup>Optional</sup> <a name="healthCheck" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.healthCheck"></a>

```typescript
public readonly healthCheck: MiseTomlSchemaBootstrapRemoteHostsHealthCheck;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck">MiseTomlSchemaBootstrapRemoteHostsHealthCheck</a>

health check for this host in a rolling apply, replacing `[bootstrap.remote.rollout] health_check`.

---

##### `identityFile`<sup>Optional</sup> <a name="identityFile" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.identityFile"></a>

```typescript
public readonly identityFile: string;
```

- *Type:* string

SSH identity file.

---

##### `installMise`<sup>Optional</sup> <a name="installMise" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.installMise"></a>

```typescript
public readonly installMise: BootstrapRemoteInstallMise;
```

- *Type:* <a href="#mise-projen.BootstrapRemoteInstallMise">BootstrapRemoteInstallMise</a>

install the provisioned mise on this host instead of only staging it.

---

##### `miseBin`<sup>Optional</sup> <a name="miseBin" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.miseBin"></a>

```typescript
public readonly miseBin: string;
```

- *Type:* string

local mise executable to upload.

---

##### `miseEnv`<sup>Optional</sup> <a name="miseEnv" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.miseEnv"></a>

```typescript
public readonly miseEnv: string[];
```

- *Type:* string[]

ordered config environments loaded by remote bootstrap.

---

##### `port`<sup>Optional</sup> <a name="port" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.port"></a>

```typescript
public readonly port: number;
```

- *Type:* number

SSH port.

---

##### `remoteMise`<sup>Optional</sup> <a name="remoteMise" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.remoteMise"></a>

```typescript
public readonly remoteMise: string;
```

- *Type:* string

existing mise executable name or path on the host.

---

##### `source`<sup>Optional</sup> <a name="source" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.source"></a>

```typescript
public readonly source: string;
```

- *Type:* string

host-specific local project directory to send.

---

##### `sshConfig`<sup>Optional</sup> <a name="sshConfig" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.sshConfig"></a>

```typescript
public readonly sshConfig: string;
```

- *Type:* string

OpenSSH client config file for this host, replacing `[bootstrap.remote] ssh_config`.

---

##### `sshOptions`<sup>Optional</sup> <a name="sshOptions" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.sshOptions"></a>

```typescript
public readonly sshOptions: string[];
```

- *Type:* string[]

OpenSSH options passed with `-o`.

---

##### `tags`<sup>Optional</sup> <a name="tags" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.tags"></a>

```typescript
public readonly tags: string[];
```

- *Type:* string[]

inventory selection tags.

---

##### `user`<sup>Optional</sup> <a name="user" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.user"></a>

```typescript
public readonly user: string;
```

- *Type:* string

SSH user.

---

##### `vars`<sup>Optional</sup> <a name="vars" id="mise-projen.MiseTomlSchemaBootstrapRemoteHosts.property.vars"></a>

```typescript
public readonly vars: any;
```

- *Type:* any

values the host's bootstrap templates read as `{{ bootstrap.host.vars.<name> }}`; they are sent to the host, so do not put secrets here.

---

### MiseTomlSchemaBootstrapRemoteHostsHealthCheck <a name="MiseTomlSchemaBootstrapRemoteHostsHealthCheck" id="mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck"></a>

health check for this host in a rolling apply, replacing `[bootstrap.remote.rollout] health_check`.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRemoteHostsHealthCheck } from 'mise-projen'

const miseTomlSchemaBootstrapRemoteHostsHealthCheck: MiseTomlSchemaBootstrapRemoteHostsHealthCheck = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck.property.host">host</a></code> | <code>string</code> | shell command run on the host over SSH, with `MISE_REMOTE_HOST` set to its inventory name; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck.property.interval">interval</a></code> | <code>string</code> | how long to wait between attempts, such as `15s` (default: `10s`). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck.property.local">local</a></code> | <code>string</code> | shell command run on this machine (`sh -c`, or `cmd /C` on Windows), with `MISE_REMOTE_HOST` set to the host's inventory name and `MISE_REMOTE_DESTINATION` to its `[user@]host`; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck.property.timeout">timeout</a></code> | <code>string</code> | how long to keep retrying a failing check before the host counts as failed, such as `10m` (default: `5m`, at most 7 days). |

---

##### `host`<sup>Optional</sup> <a name="host" id="mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck.property.host"></a>

```typescript
public readonly host: string;
```

- *Type:* string

shell command run on the host over SSH, with `MISE_REMOTE_HOST` set to its inventory name;

exit status 0 means healthy

---

##### `interval`<sup>Optional</sup> <a name="interval" id="mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck.property.interval"></a>

```typescript
public readonly interval: string;
```

- *Type:* string

how long to wait between attempts, such as `15s` (default: `10s`).

---

##### `local`<sup>Optional</sup> <a name="local" id="mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck.property.local"></a>

```typescript
public readonly local: string;
```

- *Type:* string

shell command run on this machine (`sh -c`, or `cmd /C` on Windows), with `MISE_REMOTE_HOST` set to the host's inventory name and `MISE_REMOTE_DESTINATION` to its `[user@]host`;

exit status 0 means healthy

---

##### `timeout`<sup>Optional</sup> <a name="timeout" id="mise-projen.MiseTomlSchemaBootstrapRemoteHostsHealthCheck.property.timeout"></a>

```typescript
public readonly timeout: string;
```

- *Type:* string

how long to keep retrying a failing check before the host counts as failed, such as `10m` (default: `5m`, at most 7 days).

---

### MiseTomlSchemaBootstrapRemoteRollout <a name="MiseTomlSchemaBootstrapRemoteRollout" id="mise-projen.MiseTomlSchemaBootstrapRemoteRollout"></a>

apply to the selected hosts in batches, one host at a time by default, and stop the rollout when a host fails its apply or its health check.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRemoteRollout.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRemoteRollout } from 'mise-projen'

const miseTomlSchemaBootstrapRemoteRollout: MiseTomlSchemaBootstrapRemoteRollout = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteRollout.property.batchSize">batchSize</a></code> | <code>number</code> | hosts applied at the same time in each batch (default: 1); |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteRollout.property.healthCheck">healthCheck</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck">MiseTomlSchemaBootstrapRemoteRolloutHealthCheck</a></code> | command that must succeed after a host's apply before the rollout moves on; |

---

##### `batchSize`<sup>Optional</sup> <a name="batchSize" id="mise-projen.MiseTomlSchemaBootstrapRemoteRollout.property.batchSize"></a>

```typescript
public readonly batchSize: number;
```

- *Type:* number

hosts applied at the same time in each batch (default: 1);

the next batch starts only when every host of this one applied and passed its health check

---

##### `healthCheck`<sup>Optional</sup> <a name="healthCheck" id="mise-projen.MiseTomlSchemaBootstrapRemoteRollout.property.healthCheck"></a>

```typescript
public readonly healthCheck: MiseTomlSchemaBootstrapRemoteRolloutHealthCheck;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck">MiseTomlSchemaBootstrapRemoteRolloutHealthCheck</a>

command that must succeed after a host's apply before the rollout moves on;

a host's own `health_check` replaces it

---

### MiseTomlSchemaBootstrapRemoteRolloutHealthCheck <a name="MiseTomlSchemaBootstrapRemoteRolloutHealthCheck" id="mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck"></a>

command that must succeed after a host's apply before the rollout moves on;

a host's own `health_check` replaces it

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRemoteRolloutHealthCheck } from 'mise-projen'

const miseTomlSchemaBootstrapRemoteRolloutHealthCheck: MiseTomlSchemaBootstrapRemoteRolloutHealthCheck = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck.property.host">host</a></code> | <code>string</code> | shell command run on the host over SSH, with `MISE_REMOTE_HOST` set to its inventory name; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck.property.interval">interval</a></code> | <code>string</code> | how long to wait between attempts, such as `15s` (default: `10s`). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck.property.local">local</a></code> | <code>string</code> | shell command run on this machine (`sh -c`, or `cmd /C` on Windows), with `MISE_REMOTE_HOST` set to the host's inventory name and `MISE_REMOTE_DESTINATION` to its `[user@]host`; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck.property.timeout">timeout</a></code> | <code>string</code> | how long to keep retrying a failing check before the host counts as failed, such as `10m` (default: `5m`, at most 7 days). |

---

##### `host`<sup>Optional</sup> <a name="host" id="mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck.property.host"></a>

```typescript
public readonly host: string;
```

- *Type:* string

shell command run on the host over SSH, with `MISE_REMOTE_HOST` set to its inventory name;

exit status 0 means healthy

---

##### `interval`<sup>Optional</sup> <a name="interval" id="mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck.property.interval"></a>

```typescript
public readonly interval: string;
```

- *Type:* string

how long to wait between attempts, such as `15s` (default: `10s`).

---

##### `local`<sup>Optional</sup> <a name="local" id="mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck.property.local"></a>

```typescript
public readonly local: string;
```

- *Type:* string

shell command run on this machine (`sh -c`, or `cmd /C` on Windows), with `MISE_REMOTE_HOST` set to the host's inventory name and `MISE_REMOTE_DESTINATION` to its `[user@]host`;

exit status 0 means healthy

---

##### `timeout`<sup>Optional</sup> <a name="timeout" id="mise-projen.MiseTomlSchemaBootstrapRemoteRolloutHealthCheck.property.timeout"></a>

```typescript
public readonly timeout: string;
```

- *Type:* string

how long to keep retrying a failing check before the host counts as failed, such as `10m` (default: `5m`, at most 7 days).

---

### MiseTomlSchemaBootstrapRepeat <a name="MiseTomlSchemaBootstrapRepeat" id="mise-projen.MiseTomlSchemaBootstrapRepeat"></a>

entries declared once and applied once for each item of for_each;

their keys and strings are templates that can use {{ repeat.item }} and {{ repeat.index }}

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRepeat.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRepeat } from 'mise-projen'

const miseTomlSchemaBootstrapRepeat: MiseTomlSchemaBootstrapRepeat = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeat.property.forEach">forEach</a></code> | <code>any</code> | the items to repeat for: a number N (the items 1 to N), an array, or a template that renders to a number or a JSON array, such as "{{ bootstrap.host.vars.runners \| default(value=1) }}". |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeat.property.compose">compose</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.compose] entries keyed by project name, one set per item; keys and strings are templates. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeat.property.directories">directories</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.directories] entries keyed by target path, one set per item; keys and strings are templates. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeat.property.files">files</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.files] entries keyed by target path, one set per item; keys and strings are templates. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeat.property.groups">groups</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.groups] entries keyed by group name, one set per item; keys and strings are templates. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeat.property.linux">linux</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeatLinux">MiseTomlSchemaBootstrapRepeatLinux</a></code> | Linux systemd user units, one set per item. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeat.property.macos">macos</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeatMacos">MiseTomlSchemaBootstrapRepeatMacos</a></code> | macOS launchd agents and daemons, one set per item. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeat.property.repos">repos</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.repos] entries keyed by target path, one set per item; keys and strings are templates. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeat.property.services">services</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.services] entries keyed by service name, one set per item; keys and strings are templates. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeat.property.tools">tools</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.tools] entries keyed by account name, one set per item; keys and strings are templates. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeat.property.users">users</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.users] entries keyed by user name, one set per item; keys and strings are templates. |

---

##### `forEach`<sup>Required</sup> <a name="forEach" id="mise-projen.MiseTomlSchemaBootstrapRepeat.property.forEach"></a>

```typescript
public readonly forEach: any;
```

- *Type:* any

the items to repeat for: a number N (the items 1 to N), an array, or a template that renders to a number or a JSON array, such as "{{ bootstrap.host.vars.runners | default(value=1) }}".

---

##### `compose`<sup>Optional</sup> <a name="compose" id="mise-projen.MiseTomlSchemaBootstrapRepeat.property.compose"></a>

```typescript
public readonly compose: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.compose] entries keyed by project name, one set per item; keys and strings are templates.

---

##### `directories`<sup>Optional</sup> <a name="directories" id="mise-projen.MiseTomlSchemaBootstrapRepeat.property.directories"></a>

```typescript
public readonly directories: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.directories] entries keyed by target path, one set per item; keys and strings are templates.

---

##### `files`<sup>Optional</sup> <a name="files" id="mise-projen.MiseTomlSchemaBootstrapRepeat.property.files"></a>

```typescript
public readonly files: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.files] entries keyed by target path, one set per item; keys and strings are templates.

---

##### `groups`<sup>Optional</sup> <a name="groups" id="mise-projen.MiseTomlSchemaBootstrapRepeat.property.groups"></a>

```typescript
public readonly groups: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.groups] entries keyed by group name, one set per item; keys and strings are templates.

---

##### `linux`<sup>Optional</sup> <a name="linux" id="mise-projen.MiseTomlSchemaBootstrapRepeat.property.linux"></a>

```typescript
public readonly linux: MiseTomlSchemaBootstrapRepeatLinux;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapRepeatLinux">MiseTomlSchemaBootstrapRepeatLinux</a>

Linux systemd user units, one set per item.

---

##### `macos`<sup>Optional</sup> <a name="macos" id="mise-projen.MiseTomlSchemaBootstrapRepeat.property.macos"></a>

```typescript
public readonly macos: MiseTomlSchemaBootstrapRepeatMacos;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapRepeatMacos">MiseTomlSchemaBootstrapRepeatMacos</a>

macOS launchd agents and daemons, one set per item.

---

##### `repos`<sup>Optional</sup> <a name="repos" id="mise-projen.MiseTomlSchemaBootstrapRepeat.property.repos"></a>

```typescript
public readonly repos: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.repos] entries keyed by target path, one set per item; keys and strings are templates.

---

##### `services`<sup>Optional</sup> <a name="services" id="mise-projen.MiseTomlSchemaBootstrapRepeat.property.services"></a>

```typescript
public readonly services: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.services] entries keyed by service name, one set per item; keys and strings are templates.

---

##### `tools`<sup>Optional</sup> <a name="tools" id="mise-projen.MiseTomlSchemaBootstrapRepeat.property.tools"></a>

```typescript
public readonly tools: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.tools] entries keyed by account name, one set per item; keys and strings are templates.

---

##### `users`<sup>Optional</sup> <a name="users" id="mise-projen.MiseTomlSchemaBootstrapRepeat.property.users"></a>

```typescript
public readonly users: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.users] entries keyed by user name, one set per item; keys and strings are templates.

---

### MiseTomlSchemaBootstrapRepeatLinux <a name="MiseTomlSchemaBootstrapRepeatLinux" id="mise-projen.MiseTomlSchemaBootstrapRepeatLinux"></a>

Linux systemd user units, one set per item.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRepeatLinux.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRepeatLinux } from 'mise-projen'

const miseTomlSchemaBootstrapRepeatLinux: MiseTomlSchemaBootstrapRepeatLinux = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeatLinux.property.systemd">systemd</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeatLinuxSystemd">MiseTomlSchemaBootstrapRepeatLinuxSystemd</a></code> | systemd user units, one set per item. |

---

##### `systemd`<sup>Optional</sup> <a name="systemd" id="mise-projen.MiseTomlSchemaBootstrapRepeatLinux.property.systemd"></a>

```typescript
public readonly systemd: MiseTomlSchemaBootstrapRepeatLinuxSystemd;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapRepeatLinuxSystemd">MiseTomlSchemaBootstrapRepeatLinuxSystemd</a>

systemd user units, one set per item.

---

### MiseTomlSchemaBootstrapRepeatLinuxSystemd <a name="MiseTomlSchemaBootstrapRepeatLinuxSystemd" id="mise-projen.MiseTomlSchemaBootstrapRepeatLinuxSystemd"></a>

systemd user units, one set per item.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRepeatLinuxSystemd.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRepeatLinuxSystemd } from 'mise-projen'

const miseTomlSchemaBootstrapRepeatLinuxSystemd: MiseTomlSchemaBootstrapRepeatLinuxSystemd = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeatLinuxSystemd.property.units">units</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.linux.systemd.units] entries keyed by name, one set per item; keys and strings are templates. |

---

##### `units`<sup>Optional</sup> <a name="units" id="mise-projen.MiseTomlSchemaBootstrapRepeatLinuxSystemd.property.units"></a>

```typescript
public readonly units: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.linux.systemd.units] entries keyed by name, one set per item; keys and strings are templates.

---

### MiseTomlSchemaBootstrapRepeatMacos <a name="MiseTomlSchemaBootstrapRepeatMacos" id="mise-projen.MiseTomlSchemaBootstrapRepeatMacos"></a>

macOS launchd agents and daemons, one set per item.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRepeatMacos.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRepeatMacos } from 'mise-projen'

const miseTomlSchemaBootstrapRepeatMacos: MiseTomlSchemaBootstrapRepeatMacos = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeatMacos.property.launchd">launchd</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeatMacosLaunchd">MiseTomlSchemaBootstrapRepeatMacosLaunchd</a></code> | macOS launchd agents and daemons, one set per item. |

---

##### `launchd`<sup>Optional</sup> <a name="launchd" id="mise-projen.MiseTomlSchemaBootstrapRepeatMacos.property.launchd"></a>

```typescript
public readonly launchd: MiseTomlSchemaBootstrapRepeatMacosLaunchd;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapRepeatMacosLaunchd">MiseTomlSchemaBootstrapRepeatMacosLaunchd</a>

macOS launchd agents and daemons, one set per item.

---

### MiseTomlSchemaBootstrapRepeatMacosLaunchd <a name="MiseTomlSchemaBootstrapRepeatMacosLaunchd" id="mise-projen.MiseTomlSchemaBootstrapRepeatMacosLaunchd"></a>

macOS launchd agents and daemons, one set per item.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRepeatMacosLaunchd.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRepeatMacosLaunchd } from 'mise-projen'

const miseTomlSchemaBootstrapRepeatMacosLaunchd: MiseTomlSchemaBootstrapRepeatMacosLaunchd = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeatMacosLaunchd.property.agents">agents</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.macos.launchd.agents] entries keyed by name, one set per item; keys and strings are templates. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepeatMacosLaunchd.property.daemons">daemons</a></code> | <code>{[ key: string ]: any}</code> | [bootstrap.macos.launchd.daemons] entries keyed by name, one set per item; the label is dev.mise.<name>, and keys and strings are templates. |

---

##### `agents`<sup>Optional</sup> <a name="agents" id="mise-projen.MiseTomlSchemaBootstrapRepeatMacosLaunchd.property.agents"></a>

```typescript
public readonly agents: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.macos.launchd.agents] entries keyed by name, one set per item; keys and strings are templates.

---

##### `daemons`<sup>Optional</sup> <a name="daemons" id="mise-projen.MiseTomlSchemaBootstrapRepeatMacosLaunchd.property.daemons"></a>

```typescript
public readonly daemons: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

[bootstrap.macos.launchd.daemons] entries keyed by name, one set per item; the label is dev.mise.<name>, and keys and strings are templates.

---

### MiseTomlSchemaBootstrapRepos <a name="MiseTomlSchemaBootstrapRepos" id="mise-projen.MiseTomlSchemaBootstrapRepos"></a>

git repository to clone to this path, then keep on ref when one is set.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapRepos.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapRepos } from 'mise-projen'

const miseTomlSchemaBootstrapRepos: MiseTomlSchemaBootstrapRepos = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepos.property.bare">bare</a></code> | <code>boolean</code> | clone with `--bare`, so the path is the repository itself with no working tree; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepos.property.config">config</a></code> | <code>string[]</code> | git config for the new repository as `key=value`, or a list of them, passed to `git clone --config`; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepos.property.depth">depth</a></code> | <code>number</code> | shallow clone depth passed to `git clone --depth`; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepos.property.filter">filter</a></code> | <code>string</code> | partial clone filter passed to `git clone --filter`, such as `blob:none`; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepos.property.optional">optional</a></code> | <code>boolean</code> | when git cannot clone or update this repository, warn and go on with the run instead of stopping it. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepos.property.ref">ref</a></code> | <code>string</code> | optional branch, tag, or full commit SHA to check out. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepos.property.skip">skip</a></code> | <code>boolean</code> | leave this entry out, even if a lower config declares it: mise does nothing to what it names. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepos.property.submodules">submodules</a></code> | <code>boolean</code> | clone with `--recurse-submodules`; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapRepos.property.url">url</a></code> | <code>string</code> | git repository URL. |

---

##### `bare`<sup>Optional</sup> <a name="bare" id="mise-projen.MiseTomlSchemaBootstrapRepos.property.bare"></a>

```typescript
public readonly bare: boolean;
```

- *Type:* boolean

clone with `--bare`, so the path is the repository itself with no working tree;

`update` runs `git fetch` in it. Cannot be combined with `ref` or `submodules`

---

##### `config`<sup>Optional</sup> <a name="config" id="mise-projen.MiseTomlSchemaBootstrapRepos.property.config"></a>

```typescript
public readonly config: string[];
```

- *Type:* string[]

git config for the new repository as `key=value`, or a list of them, passed to `git clone --config`;

applies to the first clone only

---

##### `depth`<sup>Optional</sup> <a name="depth" id="mise-projen.MiseTomlSchemaBootstrapRepos.property.depth"></a>

```typescript
public readonly depth: number;
```

- *Type:* number

shallow clone depth passed to `git clone --depth`;

applies to the first clone only

---

##### `filter`<sup>Optional</sup> <a name="filter" id="mise-projen.MiseTomlSchemaBootstrapRepos.property.filter"></a>

```typescript
public readonly filter: string;
```

- *Type:* string

partial clone filter passed to `git clone --filter`, such as `blob:none`;

applies to the first clone only

---

##### `optional`<sup>Optional</sup> <a name="optional" id="mise-projen.MiseTomlSchemaBootstrapRepos.property.optional"></a>

```typescript
public readonly optional: boolean;
```

- *Type:* boolean

when git cannot clone or update this repository, warn and go on with the run instead of stopping it.

---

##### `ref`<sup>Optional</sup> <a name="ref" id="mise-projen.MiseTomlSchemaBootstrapRepos.property.ref"></a>

```typescript
public readonly ref: string;
```

- *Type:* string

optional branch, tag, or full commit SHA to check out.

---

##### `skip`<sup>Optional</sup> <a name="skip" id="mise-projen.MiseTomlSchemaBootstrapRepos.property.skip"></a>

```typescript
public readonly skip: boolean;
```

- *Type:* boolean

leave this entry out, even if a lower config declares it: mise does nothing to what it names.

---

##### `submodules`<sup>Optional</sup> <a name="submodules" id="mise-projen.MiseTomlSchemaBootstrapRepos.property.submodules"></a>

```typescript
public readonly submodules: boolean;
```

- *Type:* boolean

clone with `--recurse-submodules`;

applies to the first clone only

---

##### `url`<sup>Optional</sup> <a name="url" id="mise-projen.MiseTomlSchemaBootstrapRepos.property.url"></a>

```typescript
public readonly url: string;
```

- *Type:* string

git repository URL.

---

### MiseTomlSchemaBootstrapServices <a name="MiseTomlSchemaBootstrapServices" id="mise-projen.MiseTomlSchemaBootstrapServices"></a>

existing Linux systemd unit or Windows service that mise starts, stops, enables, or masks (with scope user, an existing systemd user unit), or a user service mise defines from command or builtin.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapServices.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapServices } from 'mise-projen'

const miseTomlSchemaBootstrapServices: MiseTomlSchemaBootstrapServices = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.builtin">builtin</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesBuiltin">MiseTomlSchemaBootstrapServicesBuiltin</a></code> | A mise-provided user service. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.command">command</a></code> | <code>string</code> | User service command; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.description">description</a></code> | <code>string</code> | text the service manager shows for the service; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.enabled">enabled</a></code> | <code>boolean</code> | start the service at boot (system scope) or at login (user scope). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.environment">environment</a></code> | <code>{[ key: string ]: string}</code> | environment variables for the process; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.masked">masked</a></code> | <code>boolean</code> | keep the service from starting at all: a masked unit on Linux, the startup type Disabled on Windows; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.onChange">onChange</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesOnChange">MiseTomlSchemaBootstrapServicesOnChange</a></code> | what a running service does when a managed file that notifies it changes; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.requiresTools">requiresTools</a></code> | <code>boolean</code> | start the service only after `mise bootstrap` installs [tools] and plugin packages; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.restart">restart</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestart">MiseTomlSchemaBootstrapServicesRestart</a></code> | when to restart the process after it exits: on-failure, always, or never; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.restartWhen">restartWhen</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen">MiseTomlSchemaBootstrapServicesRestartWhen</a></code> | hold a restart or stop of the running service until a check passes. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.scope">scope</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesScope">MiseTomlSchemaBootstrapServicesScope</a></code> | Defaults to system; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.skip">skip</a></code> | <code>boolean</code> | leave this entry out, even if a lower config declares it: mise does nothing to what it names. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.state">state</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesState">MiseTomlSchemaBootstrapServicesState</a></code> | running or stopped; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServices.property.workingDirectory">workingDirectory</a></code> | <code>string</code> | directory to run the process in, with ~ expanded; |

---

##### `builtin`<sup>Optional</sup> <a name="builtin" id="mise-projen.MiseTomlSchemaBootstrapServices.property.builtin"></a>

```typescript
public readonly builtin: MiseTomlSchemaBootstrapServicesBuiltin;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapServicesBuiltin">MiseTomlSchemaBootstrapServicesBuiltin</a>

A mise-provided user service.

---

##### `command`<sup>Optional</sup> <a name="command" id="mise-projen.MiseTomlSchemaBootstrapServices.property.command"></a>

```typescript
public readonly command: string;
```

- *Type:* string

User service command;

mutually exclusive with builtin

---

##### `description`<sup>Optional</sup> <a name="description" id="mise-projen.MiseTomlSchemaBootstrapServices.property.description"></a>

```typescript
public readonly description: string;
```

- *Type:* string

text the service manager shows for the service;

user scope only

---

##### `enabled`<sup>Optional</sup> <a name="enabled" id="mise-projen.MiseTomlSchemaBootstrapServices.property.enabled"></a>

```typescript
public readonly enabled: boolean;
```

- *Type:* boolean

start the service at boot (system scope) or at login (user scope).

---

##### `environment`<sup>Optional</sup> <a name="environment" id="mise-projen.MiseTomlSchemaBootstrapServices.property.environment"></a>

```typescript
public readonly environment: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

environment variables for the process;

user scope only

---

##### `masked`<sup>Optional</sup> <a name="masked" id="mise-projen.MiseTomlSchemaBootstrapServices.property.masked"></a>

```typescript
public readonly masked: boolean;
```

- *Type:* boolean

keep the service from starting at all: a masked unit on Linux, the startup type Disabled on Windows;

system scope only

---

##### `onChange`<sup>Optional</sup> <a name="onChange" id="mise-projen.MiseTomlSchemaBootstrapServices.property.onChange"></a>

```typescript
public readonly onChange: MiseTomlSchemaBootstrapServicesOnChange;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapServicesOnChange">MiseTomlSchemaBootstrapServicesOnChange</a>

what a running service does when a managed file that notifies it changes;

system scope only

---

##### `requiresTools`<sup>Optional</sup> <a name="requiresTools" id="mise-projen.MiseTomlSchemaBootstrapServices.property.requiresTools"></a>

```typescript
public readonly requiresTools: boolean;
```

- *Type:* boolean

start the service only after `mise bootstrap` installs [tools] and plugin packages;

user scope only

---

##### `restart`<sup>Optional</sup> <a name="restart" id="mise-projen.MiseTomlSchemaBootstrapServices.property.restart"></a>

```typescript
public readonly restart: MiseTomlSchemaBootstrapServicesRestart;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestart">MiseTomlSchemaBootstrapServicesRestart</a>

when to restart the process after it exits: on-failure, always, or never;

on Windows, always and on-failure both retry failed runs only; user scope only

---

##### `restartWhen`<sup>Optional</sup> <a name="restartWhen" id="mise-projen.MiseTomlSchemaBootstrapServices.property.restartWhen"></a>

```typescript
public readonly restartWhen: MiseTomlSchemaBootstrapServicesRestartWhen;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen">MiseTomlSchemaBootstrapServicesRestartWhen</a>

hold a restart or stop of the running service until a check passes.

---

##### `scope`<sup>Optional</sup> <a name="scope" id="mise-projen.MiseTomlSchemaBootstrapServices.property.scope"></a>

```typescript
public readonly scope: MiseTomlSchemaBootstrapServicesScope;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapServicesScope">MiseTomlSchemaBootstrapServicesScope</a>
- *Default:* system; builtin implies user

Defaults to system;

builtin implies user

---

##### `skip`<sup>Optional</sup> <a name="skip" id="mise-projen.MiseTomlSchemaBootstrapServices.property.skip"></a>

```typescript
public readonly skip: boolean;
```

- *Type:* boolean

leave this entry out, even if a lower config declares it: mise does nothing to what it names.

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.MiseTomlSchemaBootstrapServices.property.state"></a>

```typescript
public readonly state: MiseTomlSchemaBootstrapServicesState;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapServicesState">MiseTomlSchemaBootstrapServicesState</a>

running or stopped;

absent removes a user service's definition (user scope only); unchanged sets enabled without starting or stopping the service (system services and existing user units only)

---

##### `workingDirectory`<sup>Optional</sup> <a name="workingDirectory" id="mise-projen.MiseTomlSchemaBootstrapServices.property.workingDirectory"></a>

```typescript
public readonly workingDirectory: string;
```

- *Type:* string

directory to run the process in, with ~ expanded;

user scope only

---

### MiseTomlSchemaBootstrapServicesRestartWhen <a name="MiseTomlSchemaBootstrapServicesRestartWhen" id="mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen"></a>

hold a restart or stop of the running service until a check passes.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapServicesRestartWhen } from 'mise-projen'

const miseTomlSchemaBootstrapServicesRestartWhen: MiseTomlSchemaBootstrapServicesRestartWhen = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen.property.run">run</a></code> | <code>string</code> | shell command that exits 0 when the service may be restarted; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen.property.interval">interval</a></code> | <code>string</code> | how long to wait between checks, such as "10s". |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen.property.onTimeout">onTimeout</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout">MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout</a></code> | what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen.property.timeout">timeout</a></code> | <code>string</code> | how long to keep running the check before giving up, such as "15m". |

---

##### `run`<sup>Required</sup> <a name="run" id="mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen.property.run"></a>

```typescript
public readonly run: string;
```

- *Type:* string

shell command that exits 0 when the service may be restarted;

run with `sh -c` (`cmd /C` on Windows) as the user who runs mise

---

##### `interval`<sup>Optional</sup> <a name="interval" id="mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen.property.interval"></a>

```typescript
public readonly interval: string;
```

- *Type:* string

how long to wait between checks, such as "10s".

---

##### `onTimeout`<sup>Optional</sup> <a name="onTimeout" id="mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen.property.onTimeout"></a>

```typescript
public readonly onTimeout: MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout">MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout</a>

what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending.

---

##### `timeout`<sup>Optional</sup> <a name="timeout" id="mise-projen.MiseTomlSchemaBootstrapServicesRestartWhen.property.timeout"></a>

```typescript
public readonly timeout: string;
```

- *Type:* string

how long to keep running the check before giving up, such as "15m".

---

### MiseTomlSchemaBootstrapSettings <a name="MiseTomlSchemaBootstrapSettings" id="mise-projen.MiseTomlSchemaBootstrapSettings"></a>

settings that mise bootstrap applies: the built-in git, host and macos, and each bootstrap settings plugin's, keyed by plugin name;

which keys a plugin accepts is up to the plugin

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapSettings.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapSettings } from 'mise-projen'

const miseTomlSchemaBootstrapSettings: MiseTomlSchemaBootstrapSettings = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettings.property.git">git</a></code> | <code>{[ key: string ]: {[ key: string ]: {[ key: string ]: any}}}</code> | global Git configuration that `git config --global` writes, by section, such as user.email or url."git@github.com:".insteadOf; `git` is built in, not a plugin. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettings.property.host">host</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsHost">MiseTomlSchemaBootstrapSettingsHost</a></code> | the machine's hostname and timezone, which mise sets at the start of `mise bootstrap`, with sudo on Linux and macOS and in an administrator terminal on Windows; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettings.property.macos">macos</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos">MiseTomlSchemaBootstrapSettingsMacos</a></code> | macOS preferences, written the way `defaults write` writes them; |

---

##### `git`<sup>Optional</sup> <a name="git" id="mise-projen.MiseTomlSchemaBootstrapSettings.property.git"></a>

```typescript
public readonly git: {[ key: string ]: {[ key: string ]: {[ key: string ]: any}}};
```

- *Type:* {[ key: string ]: {[ key: string ]: {[ key: string ]: any}}}

global Git configuration that `git config --global` writes, by section, such as user.email or url."git@github.com:".insteadOf; `git` is built in, not a plugin.

---

##### `host`<sup>Optional</sup> <a name="host" id="mise-projen.MiseTomlSchemaBootstrapSettings.property.host"></a>

```typescript
public readonly host: MiseTomlSchemaBootstrapSettingsHost;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSettingsHost">MiseTomlSchemaBootstrapSettingsHost</a>

the machine's hostname and timezone, which mise sets at the start of `mise bootstrap`, with sudo on Linux and macOS and in an administrator terminal on Windows;

`host` is built in, not a plugin

---

##### `macos`<sup>Optional</sup> <a name="macos" id="mise-projen.MiseTomlSchemaBootstrapSettings.property.macos"></a>

```typescript
public readonly macos: MiseTomlSchemaBootstrapSettingsMacos;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos">MiseTomlSchemaBootstrapSettingsMacos</a>

macOS preferences, written the way `defaults write` writes them;

`macos` is built in, not a plugin

---

### MiseTomlSchemaBootstrapSettingsHost <a name="MiseTomlSchemaBootstrapSettingsHost" id="mise-projen.MiseTomlSchemaBootstrapSettingsHost"></a>

the machine's hostname and timezone, which mise sets at the start of `mise bootstrap`, with sudo on Linux and macOS and in an administrator terminal on Windows;

`host` is built in, not a plugin

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapSettingsHost.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapSettingsHost } from 'mise-projen'

const miseTomlSchemaBootstrapSettingsHost: MiseTomlSchemaBootstrapSettingsHost = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsHost.property.hostname">hostname</a></code> | <code>string</code> | the hostname, such as "elm" or "elm.example.com": set with hostnamectl on Linux, which also keeps the 127.0.1.1 line of /etc/hosts naming it, and as HostName and ComputerName with scutil on macOS, with its first label, such as "elm", as LocalHostName, and as the computer name on Windows, from the next restart on; a Tera template, so "{{ bootstrap.host.name }}" names a remote host after its inventory entry and leaves a local machine's hostname alone. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsHost.property.timezone">timezone</a></code> | <code>string</code> | the timezone, an IANA name such as "UTC" or "Europe/Berlin": set with timedatectl on Linux, systemsetup on macOS, and as the matching Windows time zone on Windows; |

---

##### `hostname`<sup>Optional</sup> <a name="hostname" id="mise-projen.MiseTomlSchemaBootstrapSettingsHost.property.hostname"></a>

```typescript
public readonly hostname: string;
```

- *Type:* string

the hostname, such as "elm" or "elm.example.com": set with hostnamectl on Linux, which also keeps the 127.0.1.1 line of /etc/hosts naming it, and as HostName and ComputerName with scutil on macOS, with its first label, such as "elm", as LocalHostName, and as the computer name on Windows, from the next restart on; a Tera template, so "{{ bootstrap.host.name }}" names a remote host after its inventory entry and leaves a local machine's hostname alone.

---

##### `timezone`<sup>Optional</sup> <a name="timezone" id="mise-projen.MiseTomlSchemaBootstrapSettingsHost.property.timezone"></a>

```typescript
public readonly timezone: string;
```

- *Type:* string

the timezone, an IANA name such as "UTC" or "Europe/Berlin": set with timedatectl on Linux, systemsetup on macOS, and as the matching Windows time zone on Windows;

a Tera template

---

### MiseTomlSchemaBootstrapSettingsMacos <a name="MiseTomlSchemaBootstrapSettingsMacos" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos"></a>

macOS preferences, written the way `defaults write` writes them;

`macos` is built in, not a plugin

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapSettingsMacos } from 'mise-projen'

const miseTomlSchemaBootstrapSettingsMacos: MiseTomlSchemaBootstrapSettingsMacos = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.defaults">defaults</a></code> | <code>{[ key: string ]: {[ key: string ]: any}}</code> | any preference, by domain and key. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.defaultsEntries">defaultsEntries</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries">MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries</a>[]</code> | Explicit macOS preferences with a selectable host scope. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.dock">dock</a></code> | <code><a href="#mise-projen.BootstrapMacosDock">BootstrapMacosDock</a></code> | Dock preferences (com.apple.dock). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.expect">expect</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpect">MiseTomlSchemaBootstrapSettingsMacosExpect</a></code> | host state mise cannot set, because it needs a password or a person; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.finder">finder</a></code> | <code><a href="#mise-projen.BootstrapMacosFinder">BootstrapMacosFinder</a></code> | Finder preferences (com.apple.finder). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.keyboard">keyboard</a></code> | <code><a href="#mise-projen.BootstrapMacosKeyboard">BootstrapMacosKeyboard</a></code> | keyboard preferences. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.loginItems">loginItems</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosLoginItems">MiseTomlSchemaBootstrapSettingsMacosLoginItems</a></code> | applications to open at login (System Settings > General > Login Items & Extensions). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.power">power</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosPower">MiseTomlSchemaBootstrapSettingsMacosPower</a>}</code> | machine-wide power settings that `pmset -a` writes, keyed by pmset setting name, such as sleep = 0 or autorestart = true; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.spotlight">spotlight</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosSpotlight">MiseTomlSchemaBootstrapSettingsMacosSpotlight</a></code> | Spotlight, the machine-wide search index; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.trackpad">trackpad</a></code> | <code><a href="#mise-projen.BootstrapMacosTrackpad">BootstrapMacosTrackpad</a></code> | trackpad preferences. |

---

##### `defaults`<sup>Optional</sup> <a name="defaults" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.defaults"></a>

```typescript
public readonly defaults: {[ key: string ]: {[ key: string ]: any}};
```

- *Type:* {[ key: string ]: {[ key: string ]: any}}

any preference, by domain and key.

---

##### `defaultsEntries`<sup>Optional</sup> <a name="defaultsEntries" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.defaultsEntries"></a>

```typescript
public readonly defaultsEntries: MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries[];
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries">MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries</a>[]

Explicit macOS preferences with a selectable host scope.

---

##### `dock`<sup>Optional</sup> <a name="dock" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.dock"></a>

```typescript
public readonly dock: BootstrapMacosDock;
```

- *Type:* <a href="#mise-projen.BootstrapMacosDock">BootstrapMacosDock</a>

Dock preferences (com.apple.dock).

---

##### `expect`<sup>Optional</sup> <a name="expect" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.expect"></a>

```typescript
public readonly expect: MiseTomlSchemaBootstrapSettingsMacosExpect;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpect">MiseTomlSchemaBootstrapSettingsMacosExpect</a>

host state mise cannot set, because it needs a password or a person;

status reports drift and apply fails with how to fix it by hand

---

##### `finder`<sup>Optional</sup> <a name="finder" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.finder"></a>

```typescript
public readonly finder: BootstrapMacosFinder;
```

- *Type:* <a href="#mise-projen.BootstrapMacosFinder">BootstrapMacosFinder</a>

Finder preferences (com.apple.finder).

---

##### `keyboard`<sup>Optional</sup> <a name="keyboard" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.keyboard"></a>

```typescript
public readonly keyboard: BootstrapMacosKeyboard;
```

- *Type:* <a href="#mise-projen.BootstrapMacosKeyboard">BootstrapMacosKeyboard</a>

keyboard preferences.

---

##### `loginItems`<sup>Optional</sup> <a name="loginItems" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.loginItems"></a>

```typescript
public readonly loginItems: MiseTomlSchemaBootstrapSettingsMacosLoginItems;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosLoginItems">MiseTomlSchemaBootstrapSettingsMacosLoginItems</a>

applications to open at login (System Settings > General > Login Items & Extensions).

---

##### `power`<sup>Optional</sup> <a name="power" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.power"></a>

```typescript
public readonly power: {[ key: string ]: MiseTomlSchemaBootstrapSettingsMacosPower};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosPower">MiseTomlSchemaBootstrapSettingsMacosPower</a>}

machine-wide power settings that `pmset -a` writes, keyed by pmset setting name, such as sleep = 0 or autorestart = true;

mise writes only the values that differ, with sudo

---

##### `spotlight`<sup>Optional</sup> <a name="spotlight" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.spotlight"></a>

```typescript
public readonly spotlight: MiseTomlSchemaBootstrapSettingsMacosSpotlight;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosSpotlight">MiseTomlSchemaBootstrapSettingsMacosSpotlight</a>

Spotlight, the machine-wide search index;

set with sudo

---

##### `trackpad`<sup>Optional</sup> <a name="trackpad" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacos.property.trackpad"></a>

```typescript
public readonly trackpad: BootstrapMacosTrackpad;
```

- *Type:* <a href="#mise-projen.BootstrapMacosTrackpad">BootstrapMacosTrackpad</a>

trackpad preferences.

---

### MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries <a name="MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries"></a>

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries } from 'mise-projen'

const miseTomlSchemaBootstrapSettingsMacosDefaultsEntries: MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.domain">domain</a></code> | <code>string</code> | preferences domain, such as "com.apple.dock" or "NSGlobalDomain"; -g and -globalDomain mean NSGlobalDomain. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.key">key</a></code> | <code>string</code> | preference key within the domain. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.value">value</a></code> | <code>any</code> | desired value, written with the matching property list type; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.host">host</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost">MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost</a></code> | any writes the preference for every host; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.path">path</a></code> | <code>string[]</code> | Dictionary keys below the preference key; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.scope">scope</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope">MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope</a></code> | user writes the preference of the user running bootstrap; |

---

##### `domain`<sup>Required</sup> <a name="domain" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.domain"></a>

```typescript
public readonly domain: string;
```

- *Type:* string

preferences domain, such as "com.apple.dock" or "NSGlobalDomain"; -g and -globalDomain mean NSGlobalDomain.

---

##### `key`<sup>Required</sup> <a name="key" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.key"></a>

```typescript
public readonly key: string;
```

- *Type:* string

preference key within the domain.

---

##### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.value"></a>

```typescript
public readonly value: any;
```

- *Type:* any

desired value, written with the matching property list type;

replaces the selected value in full

---

##### `host`<sup>Optional</sup> <a name="host" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.host"></a>

```typescript
public readonly host: MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost">MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost</a>

any writes the preference for every host;

current writes it for this machine only, like defaults -currentHost

---

##### `path`<sup>Optional</sup> <a name="path" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.path"></a>

```typescript
public readonly path: string[];
```

- *Type:* string[]

Dictionary keys below the preference key;

omitted to replace the whole value

---

##### `scope`<sup>Optional</sup> <a name="scope" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntries.property.scope"></a>

```typescript
public readonly scope: MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope">MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope</a>

user writes the preference of the user running bootstrap;

system writes the machine-wide preference in /Library/Preferences that every user reads, with sudo

---

### MiseTomlSchemaBootstrapSettingsMacosExpect <a name="MiseTomlSchemaBootstrapSettingsMacosExpect" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpect"></a>

host state mise cannot set, because it needs a password or a person;

status reports drift and apply fails with how to fix it by hand

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpect.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapSettingsMacosExpect } from 'mise-projen'

const miseTomlSchemaBootstrapSettingsMacosExpect: MiseTomlSchemaBootstrapSettingsMacosExpect = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpect.property.autoLogin">autoLogin</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin">MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin</a></code> | the user macOS logs in automatically at boot: a user name, true for the user running bootstrap, or false for none; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpect.property.filevault">filevault</a></code> | <code>boolean</code> | whether FileVault disk encryption is on, as `fdesetup status` reports it; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpect.property.screenLock">screenLock</a></code> | <code>boolean</code> | whether the screen locks when the display sleeps or the screen saver starts, as `sysadminctl -screenLock status` reports it for the user running bootstrap (pull mode's `--user` account under `mise bootstrap pull`). |

---

##### `autoLogin`<sup>Optional</sup> <a name="autoLogin" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpect.property.autoLogin"></a>

```typescript
public readonly autoLogin: MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin">MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin</a>

the user macOS logs in automatically at boot: a user name, true for the user running bootstrap, or false for none;

a user also needs /etc/kcpassword, which macOS writes when the password is entered in System Settings

---

##### `filevault`<sup>Optional</sup> <a name="filevault" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpect.property.filevault"></a>

```typescript
public readonly filevault: boolean;
```

- *Type:* boolean

whether FileVault disk encryption is on, as `fdesetup status` reports it;

false for a machine that must boot unattended

---

##### `screenLock`<sup>Optional</sup> <a name="screenLock" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpect.property.screenLock"></a>

```typescript
public readonly screenLock: boolean;
```

- *Type:* boolean

whether the screen locks when the display sleeps or the screen saver starts, as `sysadminctl -screenLock status` reports it for the user running bootstrap (pull mode's `--user` account under `mise bootstrap pull`).

---

### MiseTomlSchemaBootstrapSettingsMacosLoginItems <a name="MiseTomlSchemaBootstrapSettingsMacosLoginItems" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosLoginItems"></a>

applications to open at login (System Settings > General > Login Items & Extensions).

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosLoginItems.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapSettingsMacosLoginItems } from 'mise-projen'

const miseTomlSchemaBootstrapSettingsMacosLoginItems: MiseTomlSchemaBootstrapSettingsMacosLoginItems = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosLoginItems.property.apps">apps</a></code> | <code>string[]</code> | application bundles to open at login: absolute or `~/` paths ending in `.app`. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosLoginItems.property.exclusive">exclusive</a></code> | <code>boolean</code> | also remove login items that are not declared (default: false, so apps that register themselves are left alone). |

---

##### `apps`<sup>Optional</sup> <a name="apps" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosLoginItems.property.apps"></a>

```typescript
public readonly apps: string[];
```

- *Type:* string[]

application bundles to open at login: absolute or `~/` paths ending in `.app`.

---

##### `exclusive`<sup>Optional</sup> <a name="exclusive" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosLoginItems.property.exclusive"></a>

```typescript
public readonly exclusive: boolean;
```

- *Type:* boolean

also remove login items that are not declared (default: false, so apps that register themselves are left alone).

---

### MiseTomlSchemaBootstrapSettingsMacosSpotlight <a name="MiseTomlSchemaBootstrapSettingsMacosSpotlight" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosSpotlight"></a>

Spotlight, the machine-wide search index;

set with sudo

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosSpotlight.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapSettingsMacosSpotlight } from 'mise-projen'

const miseTomlSchemaBootstrapSettingsMacosSpotlight: MiseTomlSchemaBootstrapSettingsMacosSpotlight = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosSpotlight.property.indexing">indexing</a></code> | <code>boolean</code> | whether Spotlight indexes the mounted volumes, as `mdutil -a -i on\|off` sets it; |

---

##### `indexing`<sup>Optional</sup> <a name="indexing" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosSpotlight.property.indexing"></a>

```typescript
public readonly indexing: boolean;
```

- *Type:* boolean

whether Spotlight indexes the mounted volumes, as `mdutil -a -i on|off` sets it;

false stops `mds_stores` from indexing build output on a CI machine

---

### MiseTomlSchemaBootstrapSsh <a name="MiseTomlSchemaBootstrapSsh" id="mise-projen.MiseTomlSchemaBootstrapSsh"></a>

SSH trust: the keys that may log in as each user, and the current user's client Host entries.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapSsh.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapSsh } from 'mise-projen'

const miseTomlSchemaBootstrapSsh: MiseTomlSchemaBootstrapSsh = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSsh.property.authorizedKeys">authorizedKeys</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys">MiseTomlSchemaBootstrapSshAuthorizedKeys</a>}</code> | the public keys that may log in as each user, keyed by user name; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSsh.property.config">config</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapSshConfig">MiseTomlSchemaBootstrapSshConfig</a>}</code> | Host entries mise keeps in a marked region of the current user's ~/.ssh/config, keyed by the Host pattern, such as "*" or "ci-* !ci-old". |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSsh.property.hardwareKeys">hardwareKeys</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapSshHardwareKeys">MiseTomlSchemaBootstrapSshHardwareKeys</a>}</code> | an SSH key each user holds in this machine's hardware, keyed by user name: the Secure Enclave on macOS, the TPM on Linux; |

---

##### `authorizedKeys`<sup>Optional</sup> <a name="authorizedKeys" id="mise-projen.MiseTomlSchemaBootstrapSsh.property.authorizedKeys"></a>

```typescript
public readonly authorizedKeys: {[ key: string ]: MiseTomlSchemaBootstrapSshAuthorizedKeys};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys">MiseTomlSchemaBootstrapSshAuthorizedKeys</a>}

the public keys that may log in as each user, keyed by user name;

written to that user's ~/.ssh/authorized_keys

---

##### `config`<sup>Optional</sup> <a name="config" id="mise-projen.MiseTomlSchemaBootstrapSsh.property.config"></a>

```typescript
public readonly config: {[ key: string ]: MiseTomlSchemaBootstrapSshConfig};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapSshConfig">MiseTomlSchemaBootstrapSshConfig</a>}

Host entries mise keeps in a marked region of the current user's ~/.ssh/config, keyed by the Host pattern, such as "*" or "ci-* !ci-old".

---

##### `hardwareKeys`<sup>Optional</sup> <a name="hardwareKeys" id="mise-projen.MiseTomlSchemaBootstrapSsh.property.hardwareKeys"></a>

```typescript
public readonly hardwareKeys: {[ key: string ]: MiseTomlSchemaBootstrapSshHardwareKeys};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaBootstrapSshHardwareKeys">MiseTomlSchemaBootstrapSshHardwareKeys</a>}

an SSH key each user holds in this machine's hardware, keyed by user name: the Secure Enclave on macOS, the TPM on Linux;

created when missing, never replaced or deleted

---

### MiseTomlSchemaBootstrapSshAuthorizedKeys <a name="MiseTomlSchemaBootstrapSshAuthorizedKeys" id="mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys"></a>

the public keys that may log in as one user.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapSshAuthorizedKeys } from 'mise-projen'

const miseTomlSchemaBootstrapSshAuthorizedKeys: MiseTomlSchemaBootstrapSshAuthorizedKeys = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys.property.keyFiles">keyFiles</a></code> | <code>string[]</code> | files of authorized_keys lines, such as .pub files, relative to the declaring config file or starting with ~/; blank lines and # comments are skipped. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys.property.keys">keys</a></code> | <code>string[]</code> | authorized_keys lines: optional options, the key type, the base64 key and an optional comment. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys.property.mode">mode</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeysMode">MiseTomlSchemaBootstrapSshAuthorizedKeysMode</a></code> | "ensure" adds the declared keys and keeps the others; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys.property.os">os</a></code> | <code>string[]</code> | OS or OS/arch selectors; |

---

##### `keyFiles`<sup>Optional</sup> <a name="keyFiles" id="mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys.property.keyFiles"></a>

```typescript
public readonly keyFiles: string[];
```

- *Type:* string[]

files of authorized_keys lines, such as .pub files, relative to the declaring config file or starting with ~/; blank lines and # comments are skipped.

---

##### `keys`<sup>Optional</sup> <a name="keys" id="mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys.property.keys"></a>

```typescript
public readonly keys: string[];
```

- *Type:* string[]

authorized_keys lines: optional options, the key type, the base64 key and an optional comment.

---

##### `mode`<sup>Optional</sup> <a name="mode" id="mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys.property.mode"></a>

```typescript
public readonly mode: MiseTomlSchemaBootstrapSshAuthorizedKeysMode;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeysMode">MiseTomlSchemaBootstrapSshAuthorizedKeysMode</a>

"ensure" adds the declared keys and keeps the others;

"exact" writes only the declared keys and removes every other one, after a backup

---

##### `os`<sup>Optional</sup> <a name="os" id="mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeys.property.os"></a>

```typescript
public readonly os: string[];
```

- *Type:* string[]

OS or OS/arch selectors;

entries on other platforms are skipped

---

### MiseTomlSchemaBootstrapSshConfig <a name="MiseTomlSchemaBootstrapSshConfig" id="mise-projen.MiseTomlSchemaBootstrapSshConfig"></a>

one Host entry in ~/.ssh/config.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapSshConfig.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapSshConfig } from 'mise-projen'

const miseTomlSchemaBootstrapSshConfig: MiseTomlSchemaBootstrapSshConfig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshConfig.property.hostname">hostname</a></code> | <code>string</code> | HostName: the real host name or address to connect to. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshConfig.property.identitiesOnly">identitiesOnly</a></code> | <code>boolean</code> | IdentitiesOnly: offer only the configured identity, not every key the agent holds. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshConfig.property.identityAgent">identityAgent</a></code> | <code>string</code> | IdentityAgent: the agent socket to use, such as ~/.ssh/tpm-agent.sock; "secretive" and "1password" name those apps' macOS sockets, and "none" turns the agent off. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshConfig.property.identityFile">identityFile</a></code> | <code>string</code> | IdentityFile: the key to offer; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshConfig.property.os">os</a></code> | <code>string[]</code> | OS or OS/arch selectors; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshConfig.property.port">port</a></code> | <code>number</code> | Port: the port to connect to. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshConfig.property.securityKeyProvider">securityKeyProvider</a></code> | <code>string</code> | SecurityKeyProvider: the library that reaches a security key; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshConfig.property.user">user</a></code> | <code>string</code> | User: the user to log in as. |

---

##### `hostname`<sup>Optional</sup> <a name="hostname" id="mise-projen.MiseTomlSchemaBootstrapSshConfig.property.hostname"></a>

```typescript
public readonly hostname: string;
```

- *Type:* string

HostName: the real host name or address to connect to.

---

##### `identitiesOnly`<sup>Optional</sup> <a name="identitiesOnly" id="mise-projen.MiseTomlSchemaBootstrapSshConfig.property.identitiesOnly"></a>

```typescript
public readonly identitiesOnly: boolean;
```

- *Type:* boolean

IdentitiesOnly: offer only the configured identity, not every key the agent holds.

---

##### `identityAgent`<sup>Optional</sup> <a name="identityAgent" id="mise-projen.MiseTomlSchemaBootstrapSshConfig.property.identityAgent"></a>

```typescript
public readonly identityAgent: string;
```

- *Type:* string

IdentityAgent: the agent socket to use, such as ~/.ssh/tpm-agent.sock; "secretive" and "1password" name those apps' macOS sockets, and "none" turns the agent off.

---

##### `identityFile`<sup>Optional</sup> <a name="identityFile" id="mise-projen.MiseTomlSchemaBootstrapSshConfig.property.identityFile"></a>

```typescript
public readonly identityFile: string;
```

- *Type:* string

IdentityFile: the key to offer;

for a key held by an agent, the .pub file picks it

---

##### `os`<sup>Optional</sup> <a name="os" id="mise-projen.MiseTomlSchemaBootstrapSshConfig.property.os"></a>

```typescript
public readonly os: string[];
```

- *Type:* string[]

OS or OS/arch selectors;

entries on other platforms are skipped

---

##### `port`<sup>Optional</sup> <a name="port" id="mise-projen.MiseTomlSchemaBootstrapSshConfig.property.port"></a>

```typescript
public readonly port: number;
```

- *Type:* number

Port: the port to connect to.

---

##### `securityKeyProvider`<sup>Optional</sup> <a name="securityKeyProvider" id="mise-projen.MiseTomlSchemaBootstrapSshConfig.property.securityKeyProvider"></a>

```typescript
public readonly securityKeyProvider: string;
```

- *Type:* string

SecurityKeyProvider: the library that reaches a security key;

/usr/lib/ssh-keychain.dylib is the Mac's Secure Enclave

---

##### `user`<sup>Optional</sup> <a name="user" id="mise-projen.MiseTomlSchemaBootstrapSshConfig.property.user"></a>

```typescript
public readonly user: string;
```

- *Type:* string

User: the user to log in as.

---

### MiseTomlSchemaBootstrapSshHardwareKeys <a name="MiseTomlSchemaBootstrapSshHardwareKeys" id="mise-projen.MiseTomlSchemaBootstrapSshHardwareKeys"></a>

an SSH key one user holds in this machine's hardware.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapSshHardwareKeys.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapSshHardwareKeys } from 'mise-projen'

const miseTomlSchemaBootstrapSshHardwareKeys: MiseTomlSchemaBootstrapSshHardwareKeys = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshHardwareKeys.property.name">name</a></code> | <code>string</code> | file name of the key in the user's ~/.ssh; the public key is this name with .pub. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshHardwareKeys.property.os">os</a></code> | <code>string[]</code> | OS or OS/arch selectors; |

---

##### `name`<sup>Optional</sup> <a name="name" id="mise-projen.MiseTomlSchemaBootstrapSshHardwareKeys.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

file name of the key in the user's ~/.ssh; the public key is this name with .pub.

---

##### `os`<sup>Optional</sup> <a name="os" id="mise-projen.MiseTomlSchemaBootstrapSshHardwareKeys.property.os"></a>

```typescript
public readonly os: string[];
```

- *Type:* string[]

OS or OS/arch selectors;

entries on other platforms are skipped

---

### MiseTomlSchemaBootstrapTools <a name="MiseTomlSchemaBootstrapTools" id="mise-projen.MiseTomlSchemaBootstrapTools"></a>

tools that mise bootstrap installs as another account, with that account's home and environment.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapTools.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapTools } from 'mise-projen'

const miseTomlSchemaBootstrapTools: MiseTomlSchemaBootstrapTools = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapTools.property.env">env</a></code> | <code>{[ key: string ]: string}</code> | environment variables the install runs with, such as CARGO_HOME, RUSTUP_HOME or MISE_DATA_DIR; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapTools.property.mise">mise</a></code> | <code>string</code> | absolute path of the mise executable the account runs, such as /usr/local/libexec/mise; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapTools.property.tools">tools</a></code> | <code>{[ key: string ]: any}</code> | tools to install for the account, keyed by tool name (options in brackets, as in "rust[profile=minimal]"); |

---

##### `env`<sup>Optional</sup> <a name="env" id="mise-projen.MiseTomlSchemaBootstrapTools.property.env"></a>

```typescript
public readonly env: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

environment variables the install runs with, such as CARGO_HOME, RUSTUP_HOME or MISE_DATA_DIR;

HOME, USER and LOGNAME come from the account and cannot be set, and SHELL (default /bin/sh) and PATH (default: a system path) can be

---

##### `mise`<sup>Optional</sup> <a name="mise" id="mise-projen.MiseTomlSchemaBootstrapTools.property.mise"></a>

```typescript
public readonly mise: string;
```

- *Type:* string

absolute path of the mise executable the account runs, such as /usr/local/libexec/mise;

defaults to the mise that runs bootstrap, which the account cannot run when it is under your home directory

---

##### `tools`<sup>Optional</sup> <a name="tools" id="mise-projen.MiseTomlSchemaBootstrapTools.property.tools"></a>

```typescript
public readonly tools: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

tools to install for the account, keyed by tool name (options in brackets, as in "rust[profile=minimal]");

each value is a version or a list of versions

---

### MiseTomlSchemaBootstrapUser <a name="MiseTomlSchemaBootstrapUser" id="mise-projen.MiseTomlSchemaBootstrapUser"></a>

current-user bootstrap settings.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapUser.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapUser } from 'mise-projen'

const miseTomlSchemaBootstrapUser: MiseTomlSchemaBootstrapUser = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUser.property.loginShell">loginShell</a></code> | <code>string</code> | current user's desired login shell, applied with `chsh -s`, or in Termux by linking `~/.termux/shell` to it; an absolute path or a bare shell name resolved after packages are installed; may be a template. |

---

##### `loginShell`<sup>Optional</sup> <a name="loginShell" id="mise-projen.MiseTomlSchemaBootstrapUser.property.loginShell"></a>

```typescript
public readonly loginShell: string;
```

- *Type:* string

current user's desired login shell, applied with `chsh -s`, or in Termux by linking `~/.termux/shell` to it; an absolute path or a bare shell name resolved after packages are installed; may be a template.

---

### MiseTomlSchemaBootstrapUsers <a name="MiseTomlSchemaBootstrapUsers" id="mise-projen.MiseTomlSchemaBootstrapUsers"></a>

local user that bootstrap creates, updates, or removes.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapUsers.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapUsers } from 'mise-projen'

const miseTomlSchemaBootstrapUsers: MiseTomlSchemaBootstrapUsers = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.comment">comment</a></code> | <code>string</code> | comment (GECOS) field, RealName on macOS, or full name on Windows, without ':', CR or LF. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.createHome">createHome</a></code> | <code>boolean</code> | create the home directory. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.exclusiveGroups">exclusiveGroups</a></code> | <code>boolean</code> | remove the user from supplementary groups not listed in groups. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.group">group</a></code> | <code>string</code> | primary group; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.groups">groups</a></code> | <code>string[]</code> | supplementary groups; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.hidden">hidden</a></code> | <code>boolean</code> | hide the user from the macOS login window and user lists (IsHidden); |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.home">home</a></code> | <code>string</code> | home directory; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.linger">linger</a></code> | <code>boolean</code> | keep the user's systemd user manager running from boot, without a login session; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.moveHome">moveHome</a></code> | <code>boolean</code> | move the existing home directory to home. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.removeHome">removeHome</a></code> | <code>boolean</code> | remove the home directory when removing the user. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.shell">shell</a></code> | <code>string</code> | login shell; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.state">state</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsersState">MiseTomlSchemaBootstrapUsersState</a></code> | whether the user should exist. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.subgids">subgids</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsersSubgids">MiseTomlSchemaBootstrapUsersSubgids</a></code> | the user's only sub-GID range in /etc/subgid, for rootless containers; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.subuids">subuids</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsersSubuids">MiseTomlSchemaBootstrapUsersSubuids</a></code> | the user's only sub-UID range in /etc/subuid, for rootless containers; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.system">system</a></code> | <code>boolean</code> | create a system user. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsers.property.uid">uid</a></code> | <code>number</code> | numeric user ID; |

---

##### `comment`<sup>Optional</sup> <a name="comment" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

comment (GECOS) field, RealName on macOS, or full name on Windows, without ':', CR or LF.

---

##### `createHome`<sup>Optional</sup> <a name="createHome" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.createHome"></a>

```typescript
public readonly createHome: boolean;
```

- *Type:* boolean

create the home directory.

---

##### `exclusiveGroups`<sup>Optional</sup> <a name="exclusiveGroups" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.exclusiveGroups"></a>

```typescript
public readonly exclusiveGroups: boolean;
```

- *Type:* boolean

remove the user from supplementary groups not listed in groups.

---

##### `group`<sup>Optional</sup> <a name="group" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.group"></a>

```typescript
public readonly group: string;
```

- *Type:* string

primary group;

required for a present user on Linux and macOS, not on Windows

---

##### `groups`<sup>Optional</sup> <a name="groups" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.groups"></a>

```typescript
public readonly groups: string[];
```

- *Type:* string[]

supplementary groups;

on Windows the local groups, by name or SID

---

##### `hidden`<sup>Optional</sup> <a name="hidden" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.hidden"></a>

```typescript
public readonly hidden: boolean;
```

- *Type:* boolean

hide the user from the macOS login window and user lists (IsHidden);

macOS only

---

##### `home`<sup>Optional</sup> <a name="home" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.home"></a>

```typescript
public readonly home: string;
```

- *Type:* string

home directory;

an absolute path without '..', ':', CR or LF

---

##### `linger`<sup>Optional</sup> <a name="linger" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.linger"></a>

```typescript
public readonly linger: boolean;
```

- *Type:* boolean

keep the user's systemd user manager running from boot, without a login session;

Linux only

---

##### `moveHome`<sup>Optional</sup> <a name="moveHome" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.moveHome"></a>

```typescript
public readonly moveHome: boolean;
```

- *Type:* boolean

move the existing home directory to home.

---

##### `removeHome`<sup>Optional</sup> <a name="removeHome" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.removeHome"></a>

```typescript
public readonly removeHome: boolean;
```

- *Type:* boolean

remove the home directory when removing the user.

---

##### `shell`<sup>Optional</sup> <a name="shell" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.shell"></a>

```typescript
public readonly shell: string;
```

- *Type:* string

login shell;

an absolute path without '..', ':', CR or LF

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.state"></a>

```typescript
public readonly state: MiseTomlSchemaBootstrapUsersState;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapUsersState">MiseTomlSchemaBootstrapUsersState</a>

whether the user should exist.

---

##### `subgids`<sup>Optional</sup> <a name="subgids" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.subgids"></a>

```typescript
public readonly subgids: MiseTomlSchemaBootstrapUsersSubgids;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapUsersSubgids">MiseTomlSchemaBootstrapUsersSubgids</a>

the user's only sub-GID range in /etc/subgid, for rootless containers;

Linux only

---

##### `subuids`<sup>Optional</sup> <a name="subuids" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.subuids"></a>

```typescript
public readonly subuids: MiseTomlSchemaBootstrapUsersSubuids;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapUsersSubuids">MiseTomlSchemaBootstrapUsersSubuids</a>

the user's only sub-UID range in /etc/subuid, for rootless containers;

Linux only

---

##### `system`<sup>Optional</sup> <a name="system" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.system"></a>

```typescript
public readonly system: boolean;
```

- *Type:* boolean

create a system user.

---

##### `uid`<sup>Optional</sup> <a name="uid" id="mise-projen.MiseTomlSchemaBootstrapUsers.property.uid"></a>

```typescript
public readonly uid: number;
```

- *Type:* number

numeric user ID;

required to create a user on macOS, not on Windows

---

### MiseTomlSchemaBootstrapUsersSubgids <a name="MiseTomlSchemaBootstrapUsersSubgids" id="mise-projen.MiseTomlSchemaBootstrapUsersSubgids"></a>

the user's only sub-GID range in /etc/subgid, for rootless containers;

Linux only

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapUsersSubgids.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapUsersSubgids } from 'mise-projen'

const miseTomlSchemaBootstrapUsersSubgids: MiseTomlSchemaBootstrapUsersSubgids = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsersSubgids.property.count">count</a></code> | <code>number</code> | number of IDs in the range. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsersSubgids.property.start">start</a></code> | <code>number</code> | first ID of the range. |

---

##### `count`<sup>Required</sup> <a name="count" id="mise-projen.MiseTomlSchemaBootstrapUsersSubgids.property.count"></a>

```typescript
public readonly count: number;
```

- *Type:* number

number of IDs in the range.

---

##### `start`<sup>Required</sup> <a name="start" id="mise-projen.MiseTomlSchemaBootstrapUsersSubgids.property.start"></a>

```typescript
public readonly start: number;
```

- *Type:* number

first ID of the range.

---

### MiseTomlSchemaBootstrapUsersSubuids <a name="MiseTomlSchemaBootstrapUsersSubuids" id="mise-projen.MiseTomlSchemaBootstrapUsersSubuids"></a>

the user's only sub-UID range in /etc/subuid, for rootless containers;

Linux only

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapUsersSubuids.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapUsersSubuids } from 'mise-projen'

const miseTomlSchemaBootstrapUsersSubuids: MiseTomlSchemaBootstrapUsersSubuids = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsersSubuids.property.count">count</a></code> | <code>number</code> | number of IDs in the range. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsersSubuids.property.start">start</a></code> | <code>number</code> | first ID of the range. |

---

##### `count`<sup>Required</sup> <a name="count" id="mise-projen.MiseTomlSchemaBootstrapUsersSubuids.property.count"></a>

```typescript
public readonly count: number;
```

- *Type:* number

number of IDs in the range.

---

##### `start`<sup>Required</sup> <a name="start" id="mise-projen.MiseTomlSchemaBootstrapUsersSubuids.property.start"></a>

```typescript
public readonly start: number;
```

- *Type:* number

first ID of the range.

---

### MiseTomlSchemaBootstrapWindows <a name="MiseTomlSchemaBootstrapWindows" id="mise-projen.MiseTomlSchemaBootstrapWindows"></a>

Windows-specific machine bootstrap config.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapWindows.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapWindows } from 'mise-projen'

const miseTomlSchemaBootstrapWindows: MiseTomlSchemaBootstrapWindows = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindows.property.firewall">firewall</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewall">MiseTomlSchemaBootstrapWindowsFirewall</a></code> | Windows firewall rules managed with `mise bootstrap firewall`. |

---

##### `firewall`<sup>Optional</sup> <a name="firewall" id="mise-projen.MiseTomlSchemaBootstrapWindows.property.firewall"></a>

```typescript
public readonly firewall: MiseTomlSchemaBootstrapWindowsFirewall;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewall">MiseTomlSchemaBootstrapWindowsFirewall</a>

Windows firewall rules managed with `mise bootstrap firewall`.

---

### MiseTomlSchemaBootstrapWindowsFirewall <a name="MiseTomlSchemaBootstrapWindowsFirewall" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewall"></a>

Windows firewall rules managed with `mise bootstrap firewall`.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewall.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapWindowsFirewall } from 'mise-projen'

const miseTomlSchemaBootstrapWindowsFirewall: MiseTomlSchemaBootstrapWindowsFirewall = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewall.property.allowLockout">allowLockout</a></code> | <code>boolean</code> | apply rule changes that can cut off the SSH session that mise runs in. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewall.property.rules">rules</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules">MiseTomlSchemaBootstrapWindowsFirewallRules</a>[]</code> | named firewall rules reconciled without deleting undeclared managed rules. |

---

##### `allowLockout`<sup>Optional</sup> <a name="allowLockout" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewall.property.allowLockout"></a>

```typescript
public readonly allowLockout: boolean;
```

- *Type:* boolean

apply rule changes that can cut off the SSH session that mise runs in.

---

##### `rules`<sup>Optional</sup> <a name="rules" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewall.property.rules"></a>

```typescript
public readonly rules: MiseTomlSchemaBootstrapWindowsFirewallRules[];
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules">MiseTomlSchemaBootstrapWindowsFirewallRules</a>[]

named firewall rules reconciled without deleting undeclared managed rules.

---

### MiseTomlSchemaBootstrapWindowsFirewallRules <a name="MiseTomlSchemaBootstrapWindowsFirewallRules" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules"></a>

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.Initializer"></a>

```typescript
import { MiseTomlSchemaBootstrapWindowsFirewallRules } from 'mise-projen'

const miseTomlSchemaBootstrapWindowsFirewallRules: MiseTomlSchemaBootstrapWindowsFirewallRules = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.name">name</a></code> | <code>string</code> | stable managed rule identifier. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.action">action</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesAction">MiseTomlSchemaBootstrapWindowsFirewallRulesAction</a></code> | what to do with matching traffic; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.destination">destination</a></code> | <code>string</code> | destination IPv4 or IPv6 CIDR network. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.direction">direction</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesDirection">MiseTomlSchemaBootstrapWindowsFirewallRulesDirection</a></code> | traffic direction the rule matches. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.port">port</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesPort">MiseTomlSchemaBootstrapWindowsFirewallRulesPort</a></code> | single port number or inclusive range at the destination of the traffic; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.profiles">profiles</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles">MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles</a>[]</code> | network profiles that the rule is for; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.program">program</a></code> | <code>string</code> | absolute path of the program that receives or sends the traffic; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.protocol">protocol</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol">MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol</a></code> | protocol to match; |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.source">source</a></code> | <code>string</code> | source IPv4 or IPv6 CIDR network. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.state">state</a></code> | <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesState">MiseTomlSchemaBootstrapWindowsFirewallRulesState</a></code> | present adds the rule; |

---

##### `name`<sup>Required</sup> <a name="name" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

stable managed rule identifier.

---

##### `action`<sup>Optional</sup> <a name="action" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.action"></a>

```typescript
public readonly action: MiseTomlSchemaBootstrapWindowsFirewallRulesAction;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesAction">MiseTomlSchemaBootstrapWindowsFirewallRulesAction</a>

what to do with matching traffic;

deny wins over every allow rule

---

##### `destination`<sup>Optional</sup> <a name="destination" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.destination"></a>

```typescript
public readonly destination: string;
```

- *Type:* string

destination IPv4 or IPv6 CIDR network.

---

##### `direction`<sup>Optional</sup> <a name="direction" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.direction"></a>

```typescript
public readonly direction: MiseTomlSchemaBootstrapWindowsFirewallRulesDirection;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesDirection">MiseTomlSchemaBootstrapWindowsFirewallRulesDirection</a>

traffic direction the rule matches.

---

##### `port`<sup>Optional</sup> <a name="port" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.port"></a>

```typescript
public readonly port: MiseTomlSchemaBootstrapWindowsFirewallRulesPort;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesPort">MiseTomlSchemaBootstrapWindowsFirewallRulesPort</a>

single port number or inclusive range at the destination of the traffic;

needs protocol

---

##### `profiles`<sup>Optional</sup> <a name="profiles" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.profiles"></a>

```typescript
public readonly profiles: MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles[];
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles">MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles</a>[]

network profiles that the rule is for;

all when unset

---

##### `program`<sup>Optional</sup> <a name="program" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.program"></a>

```typescript
public readonly program: string;
```

- *Type:* string

absolute path of the program that receives or sends the traffic;

any when unset

---

##### `protocol`<sup>Optional</sup> <a name="protocol" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.protocol"></a>

```typescript
public readonly protocol: MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol">MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol</a>

protocol to match;

any when unset

---

##### `source`<sup>Optional</sup> <a name="source" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.source"></a>

```typescript
public readonly source: string;
```

- *Type:* string

source IPv4 or IPv6 CIDR network.

---

##### `state`<sup>Optional</sup> <a name="state" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRules.property.state"></a>

```typescript
public readonly state: MiseTomlSchemaBootstrapWindowsFirewallRulesState;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesState">MiseTomlSchemaBootstrapWindowsFirewallRulesState</a>

present adds the rule;

absent removes a rule mise added earlier

---

### MiseTomlSchemaDaemonProviders <a name="MiseTomlSchemaDaemonProviders" id="mise-projen.MiseTomlSchemaDaemonProviders"></a>

A PostgreSQL, CockroachDB or NATS server that every checkout shares, with a separate database or NATS account for each.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaDaemonProviders.Initializer"></a>

```typescript
import { MiseTomlSchemaDaemonProviders } from 'mise-projen'

const miseTomlSchemaDaemonProviders: MiseTomlSchemaDaemonProviders = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonProviders.property.preset">preset</a></code> | <code><a href="#mise-projen.MiseTomlSchemaDaemonProvidersPreset">MiseTomlSchemaDaemonProvidersPreset</a></code> | Service preset that runs the server. |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonProviders.property.version">version</a></code> | <code>string</code> | Version request for the preset's tool. |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonProviders.property.dataDir">dataDir</a></code> | <code>string</code> | Persistent server data directory; |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonProviders.property.options">options</a></code> | <code>any</code> | Preset options, such as `database`. |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonProviders.property.port">port</a></code> | <code>any</code> | The server's port, the same in every checkout: a fixed port, or "auto" (the default) for the preset's default port moved by a slot derived from the provider's state directory, `$MISE_STATE_DIR/daemon-providers/<name>`, so it is never the preset's default port itself. |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonProviders.property.ports">ports</a></code> | <code>{[ key: string ]: any}</code> | Overrides for the preset's additional named ports. |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonProviders.property.readyTimeout">readyTimeout</a></code> | <code>string</code> | How long to wait for the server's readiness check before stopping it and failing the start, for example "15m". |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonProviders.property.tool">tool</a></code> | <code>string</code> | Tool to install the server from, in place of the preset's default. |

---

##### `preset`<sup>Required</sup> <a name="preset" id="mise-projen.MiseTomlSchemaDaemonProviders.property.preset"></a>

```typescript
public readonly preset: MiseTomlSchemaDaemonProvidersPreset;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaDaemonProvidersPreset">MiseTomlSchemaDaemonProvidersPreset</a>

Service preset that runs the server.

---

##### `version`<sup>Required</sup> <a name="version" id="mise-projen.MiseTomlSchemaDaemonProviders.property.version"></a>

```typescript
public readonly version: string;
```

- *Type:* string

Version request for the preset's tool.

---

##### `dataDir`<sup>Optional</sup> <a name="dataDir" id="mise-projen.MiseTomlSchemaDaemonProviders.property.dataDir"></a>

```typescript
public readonly dataDir: string;
```

- *Type:* string
- *Default:* MISE_STATE_DIR/daemon-providers/<name>/data`.

Persistent server data directory;

a relative path resolves inside the provider's state directory. Defaults to `$MISE_STATE_DIR/daemon-providers/<name>/data`.

---

##### `options`<sup>Optional</sup> <a name="options" id="mise-projen.MiseTomlSchemaDaemonProviders.property.options"></a>

```typescript
public readonly options: any;
```

- *Type:* any

Preset options, such as `database`.

---

##### `port`<sup>Optional</sup> <a name="port" id="mise-projen.MiseTomlSchemaDaemonProviders.property.port"></a>

```typescript
public readonly port: any;
```

- *Type:* any

The server's port, the same in every checkout: a fixed port, or "auto" (the default) for the preset's default port moved by a slot derived from the provider's state directory, `$MISE_STATE_DIR/daemon-providers/<name>`, so it is never the preset's default port itself.

---

##### `ports`<sup>Optional</sup> <a name="ports" id="mise-projen.MiseTomlSchemaDaemonProviders.property.ports"></a>

```typescript
public readonly ports: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

Overrides for the preset's additional named ports.

---

##### `readyTimeout`<sup>Optional</sup> <a name="readyTimeout" id="mise-projen.MiseTomlSchemaDaemonProviders.property.readyTimeout"></a>

```typescript
public readonly readyTimeout: string;
```

- *Type:* string
- *Default:* 5m".

How long to wait for the server's readiness check before stopping it and failing the start, for example "15m".

The wait includes first-start initialization. Defaults to "5m".

---

##### `tool`<sup>Optional</sup> <a name="tool" id="mise-projen.MiseTomlSchemaDaemonProviders.property.tool"></a>

```typescript
public readonly tool: string;
```

- *Type:* string

Tool to install the server from, in place of the preset's default.

---

### MiseTomlSchemaDaemonsSettings <a name="MiseTomlSchemaDaemonsSettings" id="mise-projen.MiseTomlSchemaDaemonsSettings"></a>

[experimental] Project-wide daemon options.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaDaemonsSettings.Initializer"></a>

```typescript
import { MiseTomlSchemaDaemonsSettings } from 'mise-projen'

const miseTomlSchemaDaemonsSettings: MiseTomlSchemaDaemonsSettings = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonsSettings.property.label">label</a></code> | <code>string</code> | Project component of this project's proxy hostnames, shared with other projects that set the same label, so their daemons are served as one project. |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonsSettings.property.namespace">namespace</a></code> | <code>string</code> | Fixed pitchfork namespace for this project, replacing the hashed default so other projects can refer to its daemons by qualified ID. |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonsSettings.property.namespacePerWorktree">namespacePerWorktree</a></code> | <code>boolean</code> | Append a worktree-specific suffix to an explicit namespace when the project root is a linked git worktree. |

---

##### `label`<sup>Optional</sup> <a name="label" id="mise-projen.MiseTomlSchemaDaemonsSettings.property.label"></a>

```typescript
public readonly label: string;
```

- *Type:* string

Project component of this project's proxy hostnames, shared with other projects that set the same label, so their daemons are served as one project.

Daemon IDs still use the namespace. Needs pitchfork 2.41.0 or later.

---

##### `namespace`<sup>Optional</sup> <a name="namespace" id="mise-projen.MiseTomlSchemaDaemonsSettings.property.namespace"></a>

```typescript
public readonly namespace: string;
```

- *Type:* string

Fixed pitchfork namespace for this project, replacing the hashed default so other projects can refer to its daemons by qualified ID.

---

##### `namespacePerWorktree`<sup>Optional</sup> <a name="namespacePerWorktree" id="mise-projen.MiseTomlSchemaDaemonsSettings.property.namespacePerWorktree"></a>

```typescript
public readonly namespacePerWorktree: boolean;
```

- *Type:* boolean

Append a worktree-specific suffix to an explicit namespace when the project root is a linked git worktree.

---

### MiseTomlSchemaDeps <a name="MiseTomlSchemaDeps" id="mise-projen.MiseTomlSchemaDeps"></a>

[experimental] configure deps providers.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaDeps.Initializer"></a>

```typescript
import { MiseTomlSchemaDeps } from 'mise-projen'

const miseTomlSchemaDeps: MiseTomlSchemaDeps = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.aube">aube</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.bun">bun</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.bundler">bundler</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.cargo">cargo</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.composer">composer</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.dart">dart</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.deno">deno</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.disable">disable</a></code> | <code>string[]</code> | Disable specific deps providers. |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.docker">docker</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.flutter">flutter</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.githubActions">githubActions</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.gitSubmodule">gitSubmodule</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.go">go</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.gradle">gradle</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.helm">helm</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.kubernetes">kubernetes</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.maven">maven</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.nix">nix</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.npm">npm</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.nuget">nuget</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.pip">pip</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.pnpm">pnpm</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.poetry">poetry</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.terraform">terraform</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.upgradeProviders">upgradeProviders</a></code> | <code>string[]</code> | Providers `mise deps upgrade` runs when it names none, such as "npm" or "github-actions", instead of the detected ones. |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.uv">uv</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaDeps.property.yarn">yarn</a></code> | <code><a href="#mise-projen.DepsProvider">DepsProvider</a></code> | *No description.* |

---

##### `aube`<sup>Optional</sup> <a name="aube" id="mise-projen.MiseTomlSchemaDeps.property.aube"></a>

```typescript
public readonly aube: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `bun`<sup>Optional</sup> <a name="bun" id="mise-projen.MiseTomlSchemaDeps.property.bun"></a>

```typescript
public readonly bun: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `bundler`<sup>Optional</sup> <a name="bundler" id="mise-projen.MiseTomlSchemaDeps.property.bundler"></a>

```typescript
public readonly bundler: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `cargo`<sup>Optional</sup> <a name="cargo" id="mise-projen.MiseTomlSchemaDeps.property.cargo"></a>

```typescript
public readonly cargo: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `composer`<sup>Optional</sup> <a name="composer" id="mise-projen.MiseTomlSchemaDeps.property.composer"></a>

```typescript
public readonly composer: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `dart`<sup>Optional</sup> <a name="dart" id="mise-projen.MiseTomlSchemaDeps.property.dart"></a>

```typescript
public readonly dart: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `deno`<sup>Optional</sup> <a name="deno" id="mise-projen.MiseTomlSchemaDeps.property.deno"></a>

```typescript
public readonly deno: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `disable`<sup>Optional</sup> <a name="disable" id="mise-projen.MiseTomlSchemaDeps.property.disable"></a>

```typescript
public readonly disable: string[];
```

- *Type:* string[]

Disable specific deps providers.

---

##### `docker`<sup>Optional</sup> <a name="docker" id="mise-projen.MiseTomlSchemaDeps.property.docker"></a>

```typescript
public readonly docker: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `flutter`<sup>Optional</sup> <a name="flutter" id="mise-projen.MiseTomlSchemaDeps.property.flutter"></a>

```typescript
public readonly flutter: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `githubActions`<sup>Optional</sup> <a name="githubActions" id="mise-projen.MiseTomlSchemaDeps.property.githubActions"></a>

```typescript
public readonly githubActions: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `gitSubmodule`<sup>Optional</sup> <a name="gitSubmodule" id="mise-projen.MiseTomlSchemaDeps.property.gitSubmodule"></a>

```typescript
public readonly gitSubmodule: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `go`<sup>Optional</sup> <a name="go" id="mise-projen.MiseTomlSchemaDeps.property.go"></a>

```typescript
public readonly go: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `gradle`<sup>Optional</sup> <a name="gradle" id="mise-projen.MiseTomlSchemaDeps.property.gradle"></a>

```typescript
public readonly gradle: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `helm`<sup>Optional</sup> <a name="helm" id="mise-projen.MiseTomlSchemaDeps.property.helm"></a>

```typescript
public readonly helm: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `kubernetes`<sup>Optional</sup> <a name="kubernetes" id="mise-projen.MiseTomlSchemaDeps.property.kubernetes"></a>

```typescript
public readonly kubernetes: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `maven`<sup>Optional</sup> <a name="maven" id="mise-projen.MiseTomlSchemaDeps.property.maven"></a>

```typescript
public readonly maven: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `nix`<sup>Optional</sup> <a name="nix" id="mise-projen.MiseTomlSchemaDeps.property.nix"></a>

```typescript
public readonly nix: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `npm`<sup>Optional</sup> <a name="npm" id="mise-projen.MiseTomlSchemaDeps.property.npm"></a>

```typescript
public readonly npm: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `nuget`<sup>Optional</sup> <a name="nuget" id="mise-projen.MiseTomlSchemaDeps.property.nuget"></a>

```typescript
public readonly nuget: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `pip`<sup>Optional</sup> <a name="pip" id="mise-projen.MiseTomlSchemaDeps.property.pip"></a>

```typescript
public readonly pip: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `pnpm`<sup>Optional</sup> <a name="pnpm" id="mise-projen.MiseTomlSchemaDeps.property.pnpm"></a>

```typescript
public readonly pnpm: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `poetry`<sup>Optional</sup> <a name="poetry" id="mise-projen.MiseTomlSchemaDeps.property.poetry"></a>

```typescript
public readonly poetry: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `terraform`<sup>Optional</sup> <a name="terraform" id="mise-projen.MiseTomlSchemaDeps.property.terraform"></a>

```typescript
public readonly terraform: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `upgradeProviders`<sup>Optional</sup> <a name="upgradeProviders" id="mise-projen.MiseTomlSchemaDeps.property.upgradeProviders"></a>

```typescript
public readonly upgradeProviders: string[];
```

- *Type:* string[]

Providers `mise deps upgrade` runs when it names none, such as "npm" or "github-actions", instead of the detected ones.

---

##### `uv`<sup>Optional</sup> <a name="uv" id="mise-projen.MiseTomlSchemaDeps.property.uv"></a>

```typescript
public readonly uv: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

##### `yarn`<sup>Optional</sup> <a name="yarn" id="mise-projen.MiseTomlSchemaDeps.property.yarn"></a>

```typescript
public readonly yarn: DepsProvider;
```

- *Type:* <a href="#mise-projen.DepsProvider">DepsProvider</a>

---

### MiseTomlSchemaDotfileGroups <a name="MiseTomlSchemaDotfileGroups" id="mise-projen.MiseTomlSchemaDotfileGroups"></a>

a directory tree of dotfiles deployed into a target directory.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaDotfileGroups.Initializer"></a>

```typescript
import { MiseTomlSchemaDotfileGroups } from 'mise-projen'

const miseTomlSchemaDotfileGroups: MiseTomlSchemaDotfileGroups = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroups.property.depends">depends</a></code> | <code>string[]</code> | dotfile groups (by name) and whole-file entries (by target path) mise writes before it deploys this group and its entries. |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroups.property.dotPrefix">dotPrefix</a></code> | <code>boolean</code> | deploy each source path component named "dot-<name>" as ".<name>", like GNU Stow's --dotfiles. |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroups.property.entries">entries</a></code> | <code>{[ key: string ]: any}</code> | entries for parts of the tree, written like [dotfiles] entries and applied only while the group is selected. |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroups.property.exclude">exclude</a></code> | <code>string[]</code> | glob patterns of source paths to skip, as for [dotfiles] exclude, in addition to the dotfiles.exclude setting. |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroups.property.manifest">manifest</a></code> | <code><a href="#mise-projen.MiseTomlSchemaDotfileGroupsManifest">MiseTomlSchemaDotfileGroupsManifest</a></code> | source manifest used to select managed files from the tree. |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroups.property.mode">mode</a></code> | <code><a href="#mise-projen.MiseTomlSchemaDotfileGroupsMode">MiseTomlSchemaDotfileGroupsMode</a></code> | how the tree is deployed. |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroups.property.relative">relative</a></code> | <code>boolean</code> | link by a path relative to the link's directory; |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroups.property.requiresTools">requiresTools</a></code> | <code>boolean</code> | `mise bootstrap` applies this group and its entries after it installs [tools] instead of before, for files that need one of the tools; |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroups.property.root">root</a></code> | <code>string</code> | the directory tree the group deploys, by default the directory named after the group; |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroups.property.target">target</a></code> | <code>string</code> | target directory, absolute or starting with ~/; |

---

##### `depends`<sup>Optional</sup> <a name="depends" id="mise-projen.MiseTomlSchemaDotfileGroups.property.depends"></a>

```typescript
public readonly depends: string[];
```

- *Type:* string[]

dotfile groups (by name) and whole-file entries (by target path) mise writes before it deploys this group and its entries.

---

##### `dotPrefix`<sup>Optional</sup> <a name="dotPrefix" id="mise-projen.MiseTomlSchemaDotfileGroups.property.dotPrefix"></a>

```typescript
public readonly dotPrefix: boolean;
```

- *Type:* boolean

deploy each source path component named "dot-<name>" as ".<name>", like GNU Stow's --dotfiles.

---

##### `entries`<sup>Optional</sup> <a name="entries" id="mise-projen.MiseTomlSchemaDotfileGroups.property.entries"></a>

```typescript
public readonly entries: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

entries for parts of the tree, written like [dotfiles] entries and applied only while the group is selected.

A whole-file entry is keyed by its target path and cut out of the walk; a block, line, or merge edit is keyed by the path of the file it edits, then "/" and an id. A missing source is found under the root at the entry's path inside the group's target, and a relative source starts at the root; an entry outside the group's target needs a source

---

##### `exclude`<sup>Optional</sup> <a name="exclude" id="mise-projen.MiseTomlSchemaDotfileGroups.property.exclude"></a>

```typescript
public readonly exclude: string[];
```

- *Type:* string[]

glob patterns of source paths to skip, as for [dotfiles] exclude, in addition to the dotfiles.exclude setting.

---

##### `manifest`<sup>Optional</sup> <a name="manifest" id="mise-projen.MiseTomlSchemaDotfileGroups.property.manifest"></a>

```typescript
public readonly manifest: MiseTomlSchemaDotfileGroupsManifest;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaDotfileGroupsManifest">MiseTomlSchemaDotfileGroupsManifest</a>

source manifest used to select managed files from the tree.

---

##### `mode`<sup>Optional</sup> <a name="mode" id="mise-projen.MiseTomlSchemaDotfileGroups.property.mode"></a>

```typescript
public readonly mode: MiseTomlSchemaDotfileGroupsMode;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaDotfileGroupsMode">MiseTomlSchemaDotfileGroupsMode</a>

how the tree is deployed.

---

##### `relative`<sup>Optional</sup> <a name="relative" id="mise-projen.MiseTomlSchemaDotfileGroups.property.relative"></a>

```typescript
public readonly relative: boolean;
```

- *Type:* boolean

link by a path relative to the link's directory;

overrides the dotfiles.relative_symlinks setting (ignored on Windows)

---

##### `requiresTools`<sup>Optional</sup> <a name="requiresTools" id="mise-projen.MiseTomlSchemaDotfileGroups.property.requiresTools"></a>

```typescript
public readonly requiresTools: boolean;
```

- *Type:* boolean

`mise bootstrap` applies this group and its entries after it installs [tools] instead of before, for files that need one of the tools;

`mise dot apply` treats it like any other. What depends on it waits too

---

##### `root`<sup>Optional</sup> <a name="root" id="mise-projen.MiseTomlSchemaDotfileGroups.property.root"></a>

```typescript
public readonly root: string;
```

- *Type:* string

the directory tree the group deploys, by default the directory named after the group;

a relative path resolves against dotfiles.root

---

##### `target`<sup>Optional</sup> <a name="target" id="mise-projen.MiseTomlSchemaDotfileGroups.property.target"></a>

```typescript
public readonly target: string;
```

- *Type:* string

target directory, absolute or starting with ~/;

a Tera template with the context variant targets get, such as "{{ env.HOME }}"

---

### MiseTomlSchemaFlake <a name="MiseTomlSchemaFlake" id="mise-projen.MiseTomlSchemaFlake"></a>

[experimental] the flake development shell this project's environment includes, below the project's tools and [env].

`mise activate`, `mise exec`, `mise run` and `mise env` use it; `mise install` prepares it. Only for project config

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaFlake.Initializer"></a>

```typescript
import { MiseTomlSchemaFlake } from 'mise-projen'

const miseTomlSchemaFlake: MiseTomlSchemaFlake = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaFlake.property.shell">shell</a></code> | <code>any</code> | which development shell to load: the name of one in the flake of this directory, such as "default"; |

---

##### `shell`<sup>Required</sup> <a name="shell" id="mise-projen.MiseTomlSchemaFlake.property.shell"></a>

```typescript
public readonly shell: any;
```

- *Type:* any

which development shell to load: the name of one in the flake of this directory, such as "default";

a flake directory with an optional #name, such as "./nix#ci"; or false for none, which turns off one that a config further up selects

---

### MiseTomlSchemaHistory <a name="MiseTomlSchemaHistory" id="mise-projen.MiseTomlSchemaHistory"></a>

dotfiles history: what is never captured, reload commands, and the setup repository (https://mise.jdx.dev/dotfiles/history.html).

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaHistory.Initializer"></a>

```typescript
import { MiseTomlSchemaHistory } from 'mise-projen'

const miseTomlSchemaHistory: MiseTomlSchemaHistory = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaHistory.property.encryption">encryption</a></code> | <code><a href="#mise-projen.MiseTomlSchemaHistoryEncryption">MiseTomlSchemaHistoryEncryption</a></code> | encryption for dotfiles tracked with encrypt = true. |
| <code><a href="#mise-projen.MiseTomlSchemaHistory.property.exclude">exclude</a></code> | <code>string[]</code> | globs never captured by dotfiles history; |
| <code><a href="#mise-projen.MiseTomlSchemaHistory.property.gitEmail">gitEmail</a></code> | <code>string</code> | email used for history commit authors and committers; |
| <code><a href="#mise-projen.MiseTomlSchemaHistory.property.gitName">gitName</a></code> | <code>string</code> | name used for history commit authors and committers; |
| <code><a href="#mise-projen.MiseTomlSchemaHistory.property.machine">machine</a></code> | <code>string</code> | this machine's name in per-machine streams (variants = [{ machine = true }]) instead of the name generated with the history store. |
| <code><a href="#mise-projen.MiseTomlSchemaHistory.property.origin">origin</a></code> | <code><a href="#mise-projen.MiseTomlSchemaHistoryOrigin">MiseTomlSchemaHistoryOrigin</a></code> | the setup repository this machine publishes to and fetches from; |
| <code><a href="#mise-projen.MiseTomlSchemaHistory.property.reload">reload</a></code> | <code>{[ key: string ]: string}</code> | commands run once after a rollback, undo, pull, or dotfiles apply writes a path matching the glob (trusted global or system config only). |

---

##### `encryption`<sup>Optional</sup> <a name="encryption" id="mise-projen.MiseTomlSchemaHistory.property.encryption"></a>

```typescript
public readonly encryption: MiseTomlSchemaHistoryEncryption;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaHistoryEncryption">MiseTomlSchemaHistoryEncryption</a>

encryption for dotfiles tracked with encrypt = true.

---

##### `exclude`<sup>Optional</sup> <a name="exclude" id="mise-projen.MiseTomlSchemaHistory.property.exclude"></a>

```typescript
public readonly exclude: string[];
```

- *Type:* string[]

globs never captured by dotfiles history;

a `!glob` entry re-includes a path an earlier glob excluded

---

##### `gitEmail`<sup>Optional</sup> <a name="gitEmail" id="mise-projen.MiseTomlSchemaHistory.property.gitEmail"></a>

```typescript
public readonly gitEmail: string;
```

- *Type:* string

email used for history commit authors and committers;

{hostname} expands to this machine's hostname

---

##### `gitName`<sup>Optional</sup> <a name="gitName" id="mise-projen.MiseTomlSchemaHistory.property.gitName"></a>

```typescript
public readonly gitName: string;
```

- *Type:* string

name used for history commit authors and committers;

{hostname} expands to this machine's hostname

---

##### `machine`<sup>Optional</sup> <a name="machine" id="mise-projen.MiseTomlSchemaHistory.property.machine"></a>

```typescript
public readonly machine: string;
```

- *Type:* string

this machine's name in per-machine streams (variants = [{ machine = true }]) instead of the name generated with the history store.

---

##### `origin`<sup>Optional</sup> <a name="origin" id="mise-projen.MiseTomlSchemaHistory.property.origin"></a>

```typescript
public readonly origin: MiseTomlSchemaHistoryOrigin;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaHistoryOrigin">MiseTomlSchemaHistoryOrigin</a>

the setup repository this machine publishes to and fetches from;

machine-local, written by `mise dot origin set`

---

##### `reload`<sup>Optional</sup> <a name="reload" id="mise-projen.MiseTomlSchemaHistory.property.reload"></a>

```typescript
public readonly reload: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

commands run once after a rollback, undo, pull, or dotfiles apply writes a path matching the glob (trusted global or system config only).

---

### MiseTomlSchemaHistoryEncryption <a name="MiseTomlSchemaHistoryEncryption" id="mise-projen.MiseTomlSchemaHistoryEncryption"></a>

encryption for dotfiles tracked with encrypt = true.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaHistoryEncryption.Initializer"></a>

```typescript
import { MiseTomlSchemaHistoryEncryption } from 'mise-projen'

const miseTomlSchemaHistoryEncryption: MiseTomlSchemaHistoryEncryption = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaHistoryEncryption.property.recipients">recipients</a></code> | <code>string[]</code> | shared age, SSH, or age-plugin public recipients for all encrypted dotfiles. |

---

##### `recipients`<sup>Optional</sup> <a name="recipients" id="mise-projen.MiseTomlSchemaHistoryEncryption.property.recipients"></a>

```typescript
public readonly recipients: string[];
```

- *Type:* string[]

shared age, SSH, or age-plugin public recipients for all encrypted dotfiles.

---

### MiseTomlSchemaHistoryOrigin <a name="MiseTomlSchemaHistoryOrigin" id="mise-projen.MiseTomlSchemaHistoryOrigin"></a>

the setup repository this machine publishes to and fetches from;

machine-local, written by `mise dot origin set`

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaHistoryOrigin.Initializer"></a>

```typescript
import { MiseTomlSchemaHistoryOrigin } from 'mise-projen'

const miseTomlSchemaHistoryOrigin: MiseTomlSchemaHistoryOrigin = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaHistoryOrigin.property.url">url</a></code> | <code>string</code> | the repository url. |
| <code><a href="#mise-projen.MiseTomlSchemaHistoryOrigin.property.branch">branch</a></code> | <code>string</code> | the setup branch. |

---

##### `url`<sup>Required</sup> <a name="url" id="mise-projen.MiseTomlSchemaHistoryOrigin.property.url"></a>

```typescript
public readonly url: string;
```

- *Type:* string

the repository url.

---

##### `branch`<sup>Optional</sup> <a name="branch" id="mise-projen.MiseTomlSchemaHistoryOrigin.property.branch"></a>

```typescript
public readonly branch: string;
```

- *Type:* string

the setup branch.

---

### MiseTomlSchemaOci <a name="MiseTomlSchemaOci" id="mise-projen.MiseTomlSchemaOci"></a>

[experimental] configuration for `mise oci build`.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaOci.Initializer"></a>

```typescript
import { MiseTomlSchemaOci } from 'mise-projen'

const miseTomlSchemaOci: MiseTomlSchemaOci = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.cmd">cmd</a></code> | <code>string[]</code> | Cmd baked into the image config. |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.copy">copy</a></code> | <code><a href="#mise-projen.MiseTomlSchemaOciCopy">MiseTomlSchemaOciCopy</a>[]</code> | Host files or directories copied into the image as independent layers. |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.entrypoint">entrypoint</a></code> | <code>string[]</code> | Entrypoint baked into the image config. |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.env">env</a></code> | <code>{[ key: string ]: string}</code> | Extra env vars baked into the image config. |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.from">from</a></code> | <code>string</code> | Base image reference (overrides the oci.default_from setting). |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.groupId">groupId</a></code> | <code>number</code> | Numeric GID assigned to tar layer entries. |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.labels">labels</a></code> | <code>{[ key: string ]: string}</code> | Labels baked into the image config. |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.mountPoint">mountPoint</a></code> | <code>string</code> | Override where mise installs go in the image (default /mise). |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.tag">tag</a></code> | <code>string</code> | Default tag applied to the built image. |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.user">user</a></code> | <code>string</code> | User baked into the image config. |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.userId">userId</a></code> | <code>number</code> | Numeric UID assigned to tar layer entries. |
| <code><a href="#mise-projen.MiseTomlSchemaOci.property.workdir">workdir</a></code> | <code>string</code> | Working directory baked into the image config. |

---

##### `cmd`<sup>Optional</sup> <a name="cmd" id="mise-projen.MiseTomlSchemaOci.property.cmd"></a>

```typescript
public readonly cmd: string[];
```

- *Type:* string[]

Cmd baked into the image config.

---

##### `copy`<sup>Optional</sup> <a name="copy" id="mise-projen.MiseTomlSchemaOci.property.copy"></a>

```typescript
public readonly copy: MiseTomlSchemaOciCopy[];
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaOciCopy">MiseTomlSchemaOciCopy</a>[]

Host files or directories copied into the image as independent layers.

---

##### `entrypoint`<sup>Optional</sup> <a name="entrypoint" id="mise-projen.MiseTomlSchemaOci.property.entrypoint"></a>

```typescript
public readonly entrypoint: string[];
```

- *Type:* string[]

Entrypoint baked into the image config.

---

##### `env`<sup>Optional</sup> <a name="env" id="mise-projen.MiseTomlSchemaOci.property.env"></a>

```typescript
public readonly env: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

Extra env vars baked into the image config.

---

##### `from`<sup>Optional</sup> <a name="from" id="mise-projen.MiseTomlSchemaOci.property.from"></a>

```typescript
public readonly from: string;
```

- *Type:* string

Base image reference (overrides the oci.default_from setting).

---

##### `groupId`<sup>Optional</sup> <a name="groupId" id="mise-projen.MiseTomlSchemaOci.property.groupId"></a>

```typescript
public readonly groupId: number;
```

- *Type:* number
- *Default:* user_id when unset

Numeric GID assigned to tar layer entries.

Defaults to user_id when unset

---

##### `labels`<sup>Optional</sup> <a name="labels" id="mise-projen.MiseTomlSchemaOci.property.labels"></a>

```typescript
public readonly labels: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

Labels baked into the image config.

---

##### `mountPoint`<sup>Optional</sup> <a name="mountPoint" id="mise-projen.MiseTomlSchemaOci.property.mountPoint"></a>

```typescript
public readonly mountPoint: string;
```

- *Type:* string

Override where mise installs go in the image (default /mise).

---

##### `tag`<sup>Optional</sup> <a name="tag" id="mise-projen.MiseTomlSchemaOci.property.tag"></a>

```typescript
public readonly tag: string;
```

- *Type:* string

Default tag applied to the built image.

---

##### `user`<sup>Optional</sup> <a name="user" id="mise-projen.MiseTomlSchemaOci.property.user"></a>

```typescript
public readonly user: string;
```

- *Type:* string

User baked into the image config.

---

##### `userId`<sup>Optional</sup> <a name="userId" id="mise-projen.MiseTomlSchemaOci.property.userId"></a>

```typescript
public readonly userId: number;
```

- *Type:* number

Numeric UID assigned to tar layer entries.

---

##### `workdir`<sup>Optional</sup> <a name="workdir" id="mise-projen.MiseTomlSchemaOci.property.workdir"></a>

```typescript
public readonly workdir: string;
```

- *Type:* string

Working directory baked into the image config.

---

### MiseTomlSchemaOciCopy <a name="MiseTomlSchemaOciCopy" id="mise-projen.MiseTomlSchemaOciCopy"></a>

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaOciCopy.Initializer"></a>

```typescript
import { MiseTomlSchemaOciCopy } from 'mise-projen'

const miseTomlSchemaOciCopy: MiseTomlSchemaOciCopy = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaOciCopy.property.host">host</a></code> | <code>string</code> | host path to copy, relative to the config file when not absolute. |
| <code><a href="#mise-projen.MiseTomlSchemaOciCopy.property.image">image</a></code> | <code>string</code> | absolute non-root image path without `.` or `..` components. |

---

##### `host`<sup>Required</sup> <a name="host" id="mise-projen.MiseTomlSchemaOciCopy.property.host"></a>

```typescript
public readonly host: string;
```

- *Type:* string

host path to copy, relative to the config file when not absolute.

---

##### `image`<sup>Required</sup> <a name="image" id="mise-projen.MiseTomlSchemaOciCopy.property.image"></a>

```typescript
public readonly image: string;
```

- *Type:* string

absolute non-root image path without `.` or `..` components.

---

### MiseTomlSchemaSecrets <a name="MiseTomlSchemaSecrets" id="mise-projen.MiseTomlSchemaSecrets"></a>

[experimental] Sources for mise secrets: values resolved only when mise starts a task or `mise x` command that was granted them.

Project config only.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaSecrets.Initializer"></a>

```typescript
import { MiseTomlSchemaSecrets } from 'mise-projen'

const miseTomlSchemaSecrets: MiseTomlSchemaSecrets = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaSecrets.property.fnox">fnox</a></code> | <code><a href="#mise-projen.MiseTomlSchemaSecretsFnox">MiseTomlSchemaSecretsFnox</a></code> | Use fnox (fnox.toml discovered from this config's directory). https://mise.jdx.dev/environments/secrets/fnox.html. |

---

##### `fnox`<sup>Optional</sup> <a name="fnox" id="mise-projen.MiseTomlSchemaSecrets.property.fnox"></a>

```typescript
public readonly fnox: MiseTomlSchemaSecretsFnox;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaSecretsFnox">MiseTomlSchemaSecretsFnox</a>

Use fnox (fnox.toml discovered from this config's directory). https://mise.jdx.dev/environments/secrets/fnox.html.

---

### MiseTomlSchemaSecretsFnox <a name="MiseTomlSchemaSecretsFnox" id="mise-projen.MiseTomlSchemaSecretsFnox"></a>

Use fnox (fnox.toml discovered from this config's directory). https://mise.jdx.dev/environments/secrets/fnox.html.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaSecretsFnox.Initializer"></a>

```typescript
import { MiseTomlSchemaSecretsFnox } from 'mise-projen'

const miseTomlSchemaSecretsFnox: MiseTomlSchemaSecretsFnox = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaSecretsFnox.property.profile">profile</a></code> | <code>string</code> | fnox profile (fnox -P); |

---

##### `profile`<sup>Optional</sup> <a name="profile" id="mise-projen.MiseTomlSchemaSecretsFnox.property.profile"></a>

```typescript
public readonly profile: string;
```

- *Type:* string

fnox profile (fnox -P);

defaults to FNOX_PROFILE, then "default"

---

### MiseTomlSchemaSkills <a name="MiseTomlSchemaSkills" id="mise-projen.MiseTomlSchemaSkills"></a>

A skill directory, in a GitHub, GitHub Enterprise or other git repository, in an npm package the project has installed, or elsewhere on this machine.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaSkills.Initializer"></a>

```typescript
import { MiseTomlSchemaSkills } from 'mise-projen'

const miseTomlSchemaSkills: MiseTomlSchemaSkills = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaSkills.property.source">source</a></code> | <code>string</code> | the repository that holds the skill, as `github:owner/repo` (`github:host/owner/repo` for a host in `github.enterprise_hosts`), or `git::<url>` for any repository git can clone, such as `git::ssh://git@host/org/repo.git`; the npm package that ships it, as `node_modules:package`, found in the project's `node_modules`; or the skill's directory as `path:dir`, relative to the config root. |
| <code><a href="#mise-projen.MiseTomlSchemaSkills.property.dirs">dirs</a></code> | <code>string[]</code> | the directories `mise skills sync` links the skill into, from those of the `skills.dirs` setting (`skills.global_dirs` for a global skill); every one of them when omitted. |
| <code><a href="#mise-projen.MiseTomlSchemaSkills.property.exclude">exclude</a></code> | <code>string[]</code> | globs, relative to the skill's directory, of files to leave out of the skill mise links, such as `scripts/**`; |
| <code><a href="#mise-projen.MiseTomlSchemaSkills.property.frontmatter">frontmatter</a></code> | <code>any</code> | keys to set in the YAML frontmatter of the SKILL.md mise links, after `patches`; a table merges into the table of the same name, and any other value replaces upstream's. |
| <code><a href="#mise-projen.MiseTomlSchemaSkills.property.frontmatterRemove">frontmatterRemove</a></code> | <code>string[]</code> | keys to remove from the YAML frontmatter of the SKILL.md mise links. |
| <code><a href="#mise-projen.MiseTomlSchemaSkills.property.patches">patches</a></code> | <code>string[]</code> | patch files to apply, in order, to the skill mise fetched, relative to the config root; |
| <code><a href="#mise-projen.MiseTomlSchemaSkills.property.path">path</a></code> | <code>string</code> | the skill's directory in the repository or package, the one that holds SKILL.md, or `.` for its root; `skills/<name>` when omitted. A directory followed by `/*`, such as `skills/*`, declares every skill in it, each linked under its directory's name. |
| <code><a href="#mise-projen.MiseTomlSchemaSkills.property.ref">ref</a></code> | <code>string</code> | a branch, tag or commit; |
| <code><a href="#mise-projen.MiseTomlSchemaSkills.property.version">version</a></code> | <code>string</code> | a release to follow instead of a `ref`: `latest`, or a version or version prefix such as `2`, matched against the repository's GitHub releases as for a `github:` tool. |

---

##### `source`<sup>Required</sup> <a name="source" id="mise-projen.MiseTomlSchemaSkills.property.source"></a>

```typescript
public readonly source: string;
```

- *Type:* string

the repository that holds the skill, as `github:owner/repo` (`github:host/owner/repo` for a host in `github.enterprise_hosts`), or `git::<url>` for any repository git can clone, such as `git::ssh://git@host/org/repo.git`; the npm package that ships it, as `node_modules:package`, found in the project's `node_modules`; or the skill's directory as `path:dir`, relative to the config root.

---

##### `dirs`<sup>Optional</sup> <a name="dirs" id="mise-projen.MiseTomlSchemaSkills.property.dirs"></a>

```typescript
public readonly dirs: string[];
```

- *Type:* string[]

the directories `mise skills sync` links the skill into, from those of the `skills.dirs` setting (`skills.global_dirs` for a global skill); every one of them when omitted.

---

##### `exclude`<sup>Optional</sup> <a name="exclude" id="mise-projen.MiseTomlSchemaSkills.property.exclude"></a>

```typescript
public readonly exclude: string[];
```

- *Type:* string[]

globs, relative to the skill's directory, of files to leave out of the skill mise links, such as `scripts/**`;

a glob that matches a directory leaves out everything in it. `SKILL.md` cannot be left out

---

##### `frontmatter`<sup>Optional</sup> <a name="frontmatter" id="mise-projen.MiseTomlSchemaSkills.property.frontmatter"></a>

```typescript
public readonly frontmatter: any;
```

- *Type:* any

keys to set in the YAML frontmatter of the SKILL.md mise links, after `patches`; a table merges into the table of the same name, and any other value replaces upstream's.

---

##### `frontmatterRemove`<sup>Optional</sup> <a name="frontmatterRemove" id="mise-projen.MiseTomlSchemaSkills.property.frontmatterRemove"></a>

```typescript
public readonly frontmatterRemove: string[];
```

- *Type:* string[]

keys to remove from the YAML frontmatter of the SKILL.md mise links.

---

##### `patches`<sup>Optional</sup> <a name="patches" id="mise-projen.MiseTomlSchemaSkills.property.patches"></a>

```typescript
public readonly patches: string[];
```

- *Type:* string[]

patch files to apply, in order, to the skill mise fetched, relative to the config root;

each is a unified diff such as `git diff` writes, with its paths relative to the skill's directory

---

##### `path`<sup>Optional</sup> <a name="path" id="mise-projen.MiseTomlSchemaSkills.property.path"></a>

```typescript
public readonly path: string;
```

- *Type:* string

the skill's directory in the repository or package, the one that holds SKILL.md, or `.` for its root; `skills/<name>` when omitted. A directory followed by `/*`, such as `skills/*`, declares every skill in it, each linked under its directory's name.

---

##### `ref`<sup>Optional</sup> <a name="ref" id="mise-projen.MiseTomlSchemaSkills.property.ref"></a>

```typescript
public readonly ref: string;
```

- *Type:* string

a branch, tag or commit;

the repository's default branch when omitted

---

##### `version`<sup>Optional</sup> <a name="version" id="mise-projen.MiseTomlSchemaSkills.property.version"></a>

```typescript
public readonly version: string;
```

- *Type:* string

a release to follow instead of a `ref`: `latest`, or a version or version prefix such as `2`, matched against the repository's GitHub releases as for a `github:` tool.

---

### MiseTomlSchemaUpgradePrs <a name="MiseTomlSchemaUpgradePrs" id="mise-projen.MiseTomlSchemaUpgradePrs"></a>

[experimental] groups that split `mise upgrade --pr` into one pull request each.

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaUpgradePrs.Initializer"></a>

```typescript
import { MiseTomlSchemaUpgradePrs } from 'mise-projen'

const miseTomlSchemaUpgradePrs: MiseTomlSchemaUpgradePrs = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.automerge">automerge</a></code> | <code>boolean</code> | turn on auto-merge for the pull request of every group that does not set its own automerge. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.automergeBreaking">automergeBreaking</a></code> | <code>boolean</code> | also turn on auto-merge for pull requests with an update its provider calls breaking, in every group that has automerge and does not set its own automerge_breaking; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.branchPrefix">branchPrefix</a></code> | <code>string</code> | what each group's branch name starts with; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.commitMessage">commitMessage</a></code> | <code>string</code> | the first line of each group's commit message, which is also its pull request's title: a Tera template with `summary` (what mise changed, starting in lowercase, such as "update node to 26.15.0"), `group` (the group's name) and `breaking` (true in a breaking update's own pull request). |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.dashboard">dashboard</a></code> | <code>boolean</code> | keep one issue in the repository that lists, for each group, its open pull requests, the releases waiting for minimum_release_age, the pull requests someone closed that are not opened again, and whether its last run failed; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.extends">extends</a></code> | <code>string</code> | a shared file to take `[upgrade_prs]` from, which this table adds to and overrides: a `git::` URL of a TOML file that holds only `[upgrade_prs]`, such as "git::https://github.com/org/shared.git//upgrade-prs.toml", with `?ref=` for a branch, a tag or a commit other than the default branch. A group here comes before the shared ones, or changes the keys it sets in the shared group of its name. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.fixupAuthors">fixupAuthors</a></code> | <code>string[]</code> | author emails, such as a CI bot's, whose commits on top of mise's commit are fixups: mise keeps them while it has nothing new for the pull request and replaces them with its next update, instead of leaving the branch alone as it does for other commits. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.groups">groups</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups">MiseTomlSchemaUpgradePrsGroups</a>}</code> | the groups, each opening its own pull request on the branch named after it. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.minimumReleaseAge">minimumReleaseAge</a></code> | <code>string</code> | only upgrade to releases older than this duration (7d) or published before this date, in every group that does not set its own. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.releaseNotes">releaseNotes</a></code> | <code>boolean</code> | comment the release notes of the new versions on each pull request, copied from the GitHub releases of the tools and packages it updates; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.schedule">schedule</a></code> | <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsSchedule">MiseTomlSchemaUpgradePrsSchedule</a>[]</code> | the days, in UTC, on which `mise upgrade --pr` runs the regular updates of every group that does not set its own schedule: "daily", a day such as "monday", or a list of days. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrs.property.security">security</a></code> | <code>boolean</code> | on the days a group's schedule leaves out, open a pull request with only the updates that fix a known vulnerability; |

---

##### `automerge`<sup>Optional</sup> <a name="automerge" id="mise-projen.MiseTomlSchemaUpgradePrs.property.automerge"></a>

```typescript
public readonly automerge: boolean;
```

- *Type:* boolean

turn on auto-merge for the pull request of every group that does not set its own automerge.

---

##### `automergeBreaking`<sup>Optional</sup> <a name="automergeBreaking" id="mise-projen.MiseTomlSchemaUpgradePrs.property.automergeBreaking"></a>

```typescript
public readonly automergeBreaking: boolean;
```

- *Type:* boolean

also turn on auto-merge for pull requests with an update its provider calls breaking, in every group that has automerge and does not set its own automerge_breaking;

without it those wait for review

---

##### `branchPrefix`<sup>Optional</sup> <a name="branchPrefix" id="mise-projen.MiseTomlSchemaUpgradePrs.property.branchPrefix"></a>

```typescript
public readonly branchPrefix: string;
```

- *Type:* string

what each group's branch name starts with;

the group's name follows it

---

##### `commitMessage`<sup>Optional</sup> <a name="commitMessage" id="mise-projen.MiseTomlSchemaUpgradePrs.property.commitMessage"></a>

```typescript
public readonly commitMessage: string;
```

- *Type:* string

the first line of each group's commit message, which is also its pull request's title: a Tera template with `summary` (what mise changed, starting in lowercase, such as "update node to 26.15.0"), `group` (the group's name) and `breaking` (true in a breaking update's own pull request).

---

##### `dashboard`<sup>Optional</sup> <a name="dashboard" id="mise-projen.MiseTomlSchemaUpgradePrs.property.dashboard"></a>

```typescript
public readonly dashboard: boolean;
```

- *Type:* boolean

keep one issue in the repository that lists, for each group, its open pull requests, the releases waiting for minimum_release_age, the pull requests someone closed that are not opened again, and whether its last run failed;

needs a token with write access to Issues

---

##### `extends`<sup>Optional</sup> <a name="extends" id="mise-projen.MiseTomlSchemaUpgradePrs.property.extends"></a>

```typescript
public readonly extends: string;
```

- *Type:* string

a shared file to take `[upgrade_prs]` from, which this table adds to and overrides: a `git::` URL of a TOML file that holds only `[upgrade_prs]`, such as "git::https://github.com/org/shared.git//upgrade-prs.toml", with `?ref=` for a branch, a tag or a commit other than the default branch. A group here comes before the shared ones, or changes the keys it sets in the shared group of its name.

---

##### `fixupAuthors`<sup>Optional</sup> <a name="fixupAuthors" id="mise-projen.MiseTomlSchemaUpgradePrs.property.fixupAuthors"></a>

```typescript
public readonly fixupAuthors: string[];
```

- *Type:* string[]

author emails, such as a CI bot's, whose commits on top of mise's commit are fixups: mise keeps them while it has nothing new for the pull request and replaces them with its next update, instead of leaving the branch alone as it does for other commits.

Matched without regard to case. A commit whose message ends with a `Mise-Upgrade-Fixup: <branch>` trailer is a fixup whoever made it

---

##### `groups`<sup>Optional</sup> <a name="groups" id="mise-projen.MiseTomlSchemaUpgradePrs.property.groups"></a>

```typescript
public readonly groups: {[ key: string ]: MiseTomlSchemaUpgradePrsGroups};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups">MiseTomlSchemaUpgradePrsGroups</a>}

the groups, each opening its own pull request on the branch named after it.

---

##### `minimumReleaseAge`<sup>Optional</sup> <a name="minimumReleaseAge" id="mise-projen.MiseTomlSchemaUpgradePrs.property.minimumReleaseAge"></a>

```typescript
public readonly minimumReleaseAge: string;
```

- *Type:* string

only upgrade to releases older than this duration (7d) or published before this date, in every group that does not set its own.

---

##### `releaseNotes`<sup>Optional</sup> <a name="releaseNotes" id="mise-projen.MiseTomlSchemaUpgradePrs.property.releaseNotes"></a>

```typescript
public readonly releaseNotes: boolean;
```

- *Type:* boolean

comment the release notes of the new versions on each pull request, copied from the GitHub releases of the tools and packages it updates;

set to false to leave them out

---

##### `schedule`<sup>Optional</sup> <a name="schedule" id="mise-projen.MiseTomlSchemaUpgradePrs.property.schedule"></a>

```typescript
public readonly schedule: MiseTomlSchemaUpgradePrsSchedule[];
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaUpgradePrsSchedule">MiseTomlSchemaUpgradePrsSchedule</a>[]

the days, in UTC, on which `mise upgrade --pr` runs the regular updates of every group that does not set its own schedule: "daily", a day such as "monday", or a list of days.

On the other days a group takes only security fixes. An empty list leaves only those. A group that --group names runs on any day

---

##### `security`<sup>Optional</sup> <a name="security" id="mise-projen.MiseTomlSchemaUpgradePrs.property.security"></a>

```typescript
public readonly security: boolean;
```

- *Type:* boolean

on the days a group's schedule leaves out, open a pull request with only the updates that fix a known vulnerability;

set to false to do nothing on those days

---

### MiseTomlSchemaUpgradePrsGroups <a name="MiseTomlSchemaUpgradePrsGroups" id="mise-projen.MiseTomlSchemaUpgradePrsGroups"></a>

one pull request: the tools and the dependency provider packages it takes, and how it upgrades them;

any other key names a dependency provider (cargo, npm, bundler, go, poetry, uv, composer, nuget, maven, gradle, github-actions, docker, kubernetes, helm, git-submodule, nix, terraform, pip, or a [deps.<name>.upgrade] provider) and lists globs of the package names it takes

#### Initializer <a name="Initializer" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.Initializer"></a>

```typescript
import { MiseTomlSchemaUpgradePrsGroups } from 'mise-projen'

const miseTomlSchemaUpgradePrsGroups: MiseTomlSchemaUpgradePrsGroups = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.ageExclude">ageExclude</a></code> | <code>string[]</code> | packages exempt from minimum_release_age: crates, npm, Composer, NuGet, Maven and Gradle packages, Go modules, GitHub Actions repositories, Docker images, Helm charts, git submodules, or Terraform providers and modules. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.allowedVersions">allowedVersions</a></code> | <code>{[ key: string ]: string}</code> | the versions this group may take of cargo or npm packages, by a glob of package names: a range as Cargo or npm writes one, such as typescript = "<7". |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.automerge">automerge</a></code> | <code>boolean</code> | turn on auto-merge for the group's pull request, so it merges once its required checks pass, by squash if the repository allows it, else a merge commit, else rebase, or on GitLab as the project is set up; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.automergeBreaking">automergeBreaking</a></code> | <code>boolean</code> | also turn on auto-merge for pull requests with an update its provider calls breaking, when the group has automerge; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.breaking">breaking</a></code> | <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsBreaking">MiseTomlSchemaUpgradePrsGroupsBreaking</a></code> | "separate" opens a pull request of its own, on the <group branch>--<provider>/<package> branch, for each package update its provider calls breaking; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.bump">bump</a></code> | <code>boolean</code> | upgrade past the configured ranges and write the new versions, as `mise upgrade --bump` and `mise deps upgrade --bump` do. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.bumpWhen">bumpWhen</a></code> | <code>string</code> | an expr-lang condition that bump and pin wait for, such as `semver(rust_version, ">1.97")`: while it is false, the group updates only within the configured ranges. It sees `rust_version`, the rust-version of the Cargo.toml in the group's directory, and `semver(version, range)` compares a version with a range as Cargo writes one. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.commitMessage">commitMessage</a></code> | <code>string</code> | the first line of this group's commit message and its pull request's title; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.dir">dir</a></code> | <code>string</code> | the directory, relative to the project of the config that declares [upgrade_prs], whose config and dependencies this group upgrades; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.enabled">enabled</a></code> | <code>boolean</code> | false leaves the group out, such as one a shared file declares; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.excludePackages">excludePackages</a></code> | <code>string[]</code> | packages this group leaves as they are: globs of cargo, npm, go, bundler, composer, nuget, maven, gradle, poetry, uv, pip and `plan` provider packages, or the exact name of an action, reusable workflow, image, image:tag, chart, submodule, flake input, or Terraform provider or module; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.excludePaths">excludePaths</a></code> | <code>string[]</code> | project-relative files or directories the nuget, maven, gradle, docker, kubernetes, helm, terraform and pip providers skip. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.excludeTools">excludeTools</a></code> | <code>string[]</code> | globs of tools this group leaves to a later group. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.includeTaskTools">includeTaskTools</a></code> | <code>boolean</code> | also take the tools that tasks declare in their own `tools`, by the same `tools` and `exclude_tools`, as `mise upgrade --include-task-tools` does. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.minimumReleaseAge">minimumReleaseAge</a></code> | <code>string</code> | only upgrade to releases older than this duration (7d) or published before this date; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.pin">pin</a></code> | <code>boolean</code> | write the exact version each tool resolves to, as `mise upgrade --bump --pin` does; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.schedule">schedule</a></code> | <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule">MiseTomlSchemaUpgradePrsGroupsSchedule</a>[]</code> | the days, in UTC, on which `mise upgrade --pr` runs this group's regular updates: "daily", a day such as "monday", or a list of days; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.security">security</a></code> | <code>boolean</code> | whether the group takes security fixes on the days its schedule leaves out; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.sourceUrls">sourceUrls</a></code> | <code>string[]</code> | globs of the source repository URLs this group's packages come from, such as "https://github.com/jdx/*"; a package must match one as well as its provider's globs. Only cargo packages have one, read from each crate's `repository` with `cargo metadata`. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.tools">tools</a></code> | <code>string[]</code> | globs of the tools this group upgrades, as named in [tools]; |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroups.property.verify">verify</a></code> | <code>string</code> | a task to run after upgrading; |

---

##### `ageExclude`<sup>Optional</sup> <a name="ageExclude" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.ageExclude"></a>

```typescript
public readonly ageExclude: string[];
```

- *Type:* string[]

packages exempt from minimum_release_age: crates, npm, Composer, NuGet, Maven and Gradle packages, Go modules, GitHub Actions repositories, Docker images, Helm charts, git submodules, or Terraform providers and modules.

---

##### `allowedVersions`<sup>Optional</sup> <a name="allowedVersions" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.allowedVersions"></a>

```typescript
public readonly allowedVersions: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

the versions this group may take of cargo or npm packages, by a glob of package names: a range as Cargo or npm writes one, such as typescript = "<7".

Newer releases within the range still arrive. Only for groups that take no other provider

---

##### `automerge`<sup>Optional</sup> <a name="automerge" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.automerge"></a>

```typescript
public readonly automerge: boolean;
```

- *Type:* boolean

turn on auto-merge for the group's pull request, so it merges once its required checks pass, by squash if the repository allows it, else a merge commit, else rebase, or on GitLab as the project is set up;

a pull request with an update its provider calls breaking waits for review unless automerge_breaking is set; overrides upgrade_prs.automerge

---

##### `automergeBreaking`<sup>Optional</sup> <a name="automergeBreaking" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.automergeBreaking"></a>

```typescript
public readonly automergeBreaking: boolean;
```

- *Type:* boolean

also turn on auto-merge for pull requests with an update its provider calls breaking, when the group has automerge;

overrides upgrade_prs.automerge_breaking

---

##### `breaking`<sup>Optional</sup> <a name="breaking" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.breaking"></a>

```typescript
public readonly breaking: MiseTomlSchemaUpgradePrsGroupsBreaking;
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsBreaking">MiseTomlSchemaUpgradePrsGroupsBreaking</a>

"separate" opens a pull request of its own, on the <group branch>--<provider>/<package> branch, for each package update its provider calls breaking;

"grouped" opens one for all of them, on the <group branch>--breaking branch; tools are never split

---

##### `bump`<sup>Optional</sup> <a name="bump" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.bump"></a>

```typescript
public readonly bump: boolean;
```

- *Type:* boolean

upgrade past the configured ranges and write the new versions, as `mise upgrade --bump` and `mise deps upgrade --bump` do.

---

##### `bumpWhen`<sup>Optional</sup> <a name="bumpWhen" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.bumpWhen"></a>

```typescript
public readonly bumpWhen: string;
```

- *Type:* string

an expr-lang condition that bump and pin wait for, such as `semver(rust_version, ">1.97")`: while it is false, the group updates only within the configured ranges. It sees `rust_version`, the rust-version of the Cargo.toml in the group's directory, and `semver(version, range)` compares a version with a range as Cargo writes one.

---

##### `commitMessage`<sup>Optional</sup> <a name="commitMessage" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.commitMessage"></a>

```typescript
public readonly commitMessage: string;
```

- *Type:* string

the first line of this group's commit message and its pull request's title;

overrides upgrade_prs.commit_message

---

##### `dir`<sup>Optional</sup> <a name="dir" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.dir"></a>

```typescript
public readonly dir: string;
```

- *Type:* string

the directory, relative to the project of the config that declares [upgrade_prs], whose config and dependencies this group upgrades;

its tools are those that config declares

---

##### `enabled`<sup>Optional</sup> <a name="enabled" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.enabled"></a>

```typescript
public readonly enabled: boolean;
```

- *Type:* boolean

false leaves the group out, such as one a shared file declares;

what it would take goes to a later group

---

##### `excludePackages`<sup>Optional</sup> <a name="excludePackages" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.excludePackages"></a>

```typescript
public readonly excludePackages: string[];
```

- *Type:* string[]

packages this group leaves as they are: globs of cargo, npm, go, bundler, composer, nuget, maven, gradle, poetry, uv, pip and `plan` provider packages, or the exact name of an action, reusable workflow, image, image:tag, chart, submodule, flake input, or Terraform provider or module;

they do not go to a later group, and an excluded action is left alone by every group in the same directory. An update that would still move one, because another package needs a newer release of it, fails. Custom `run` providers update everything, so a group that takes one cannot set it

---

##### `excludePaths`<sup>Optional</sup> <a name="excludePaths" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.excludePaths"></a>

```typescript
public readonly excludePaths: string[];
```

- *Type:* string[]

project-relative files or directories the nuget, maven, gradle, docker, kubernetes, helm, terraform and pip providers skip.

---

##### `excludeTools`<sup>Optional</sup> <a name="excludeTools" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.excludeTools"></a>

```typescript
public readonly excludeTools: string[];
```

- *Type:* string[]

globs of tools this group leaves to a later group.

---

##### `includeTaskTools`<sup>Optional</sup> <a name="includeTaskTools" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.includeTaskTools"></a>

```typescript
public readonly includeTaskTools: boolean;
```

- *Type:* boolean

also take the tools that tasks declare in their own `tools`, by the same `tools` and `exclude_tools`, as `mise upgrade --include-task-tools` does.

A task's tool is upgraded by itself, and with bump or pin its new version is written where the task declares it, except that a version from a template expression or a remote task file stays as it is, with a warning

---

##### `minimumReleaseAge`<sup>Optional</sup> <a name="minimumReleaseAge" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.minimumReleaseAge"></a>

```typescript
public readonly minimumReleaseAge: string;
```

- *Type:* string

only upgrade to releases older than this duration (7d) or published before this date;

overrides upgrade_prs.minimum_release_age

---

##### `pin`<sup>Optional</sup> <a name="pin" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.pin"></a>

```typescript
public readonly pin: boolean;
```

- *Type:* boolean

write the exact version each tool resolves to, as `mise upgrade --bump --pin` does;

implies bump for tools

---

##### `schedule`<sup>Optional</sup> <a name="schedule" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.schedule"></a>

```typescript
public readonly schedule: MiseTomlSchemaUpgradePrsGroupsSchedule[];
```

- *Type:* <a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule">MiseTomlSchemaUpgradePrsGroupsSchedule</a>[]

the days, in UTC, on which `mise upgrade --pr` runs this group's regular updates: "daily", a day such as "monday", or a list of days;

overrides upgrade_prs.schedule

---

##### `security`<sup>Optional</sup> <a name="security" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.security"></a>

```typescript
public readonly security: boolean;
```

- *Type:* boolean

whether the group takes security fixes on the days its schedule leaves out;

overrides upgrade_prs.security

---

##### `sourceUrls`<sup>Optional</sup> <a name="sourceUrls" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.sourceUrls"></a>

```typescript
public readonly sourceUrls: string[];
```

- *Type:* string[]

globs of the source repository URLs this group's packages come from, such as "https://github.com/jdx/*"; a package must match one as well as its provider's globs. Only cargo packages have one, read from each crate's `repository` with `cargo metadata`.

---

##### `tools`<sup>Optional</sup> <a name="tools" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.tools"></a>

```typescript
public readonly tools: string[];
```

- *Type:* string[]

globs of the tools this group upgrades, as named in [tools];

a tool goes to the first group with bump or pin that matches it and to the first without, and the one with bump then only changes its requirement

---

##### `verify`<sup>Optional</sup> <a name="verify" id="mise-projen.MiseTomlSchemaUpgradePrsGroups.property.verify"></a>

```typescript
public readonly verify: string;
```

- *Type:* string

a task to run after upgrading;

the group opens no pull request if it fails

---

### Monorepo <a name="Monorepo" id="mise-projen.Monorepo"></a>

Configuration for monorepo task discovery.

#### Initializer <a name="Initializer" id="mise-projen.Monorepo.Initializer"></a>

```typescript
import { Monorepo } from 'mise-projen'

const monorepo: Monorepo = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.Monorepo.property.affectedIgnore">affectedIgnore</a></code> | <code>string[]</code> | Paths, relative to the monorepo root, whose changes select no project for `mise run --affected`, such as README.md or .github/renovate.json. Uses the same glob syntax as task sources; a path that also matches task_config.global_inputs still selects every project. |
| <code><a href="#mise-projen.Monorepo.property.configRoots">configRoots</a></code> | <code>string[]</code> | Explicit list of config root paths for monorepo task discovery. |
| <code><a href="#mise-projen.Monorepo.property.lockfile">lockfile</a></code> | <code>boolean</code> | Use a single lockfile at the monorepo root for descendant config roots. |
| <code><a href="#mise-projen.Monorepo.property.pathAliases">pathAliases</a></code> | <code>{[ key: string ]: string}</code> | Short names for configured monorepo task roots. |
| <code><a href="#mise-projen.Monorepo.property.projects">projects</a></code> | <code>{[ key: string ]: <a href="#mise-projen.MonorepoProjects">MonorepoProjects</a>}</code> | Explicit additions, removals, and overrides applied to provider-inferred workspace projects. |
| <code><a href="#mise-projen.Monorepo.property.taskDefaults">taskDefaults</a></code> | <code>{[ key: string ]: any}</code> | Task defaults applied by task name across inferred and explicit workspace projects. |

---

##### `affectedIgnore`<sup>Optional</sup> <a name="affectedIgnore" id="mise-projen.Monorepo.property.affectedIgnore"></a>

```typescript
public readonly affectedIgnore: string[];
```

- *Type:* string[]

Paths, relative to the monorepo root, whose changes select no project for `mise run --affected`, such as README.md or .github/renovate.json. Uses the same glob syntax as task sources; a path that also matches task_config.global_inputs still selects every project.

---

##### `configRoots`<sup>Optional</sup> <a name="configRoots" id="mise-projen.Monorepo.property.configRoots"></a>

```typescript
public readonly configRoots: string[];
```

- *Type:* string[]

Explicit list of config root paths for monorepo task discovery.

Supports single-level glob patterns (*). When set, skips filesystem walking for better performance.

---

##### `lockfile`<sup>Optional</sup> <a name="lockfile" id="mise-projen.Monorepo.property.lockfile"></a>

```typescript
public readonly lockfile: boolean;
```

- *Type:* boolean

Use a single lockfile at the monorepo root for descendant config roots.

true opts in now, false keeps lockfiles next to subproject configs, and unset keeps the current behavior until the scheduled default flip.

---

##### `pathAliases`<sup>Optional</sup> <a name="pathAliases" id="mise-projen.Monorepo.property.pathAliases"></a>

```typescript
public readonly pathAliases: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

Short names for configured monorepo task roots.

Keys are single path segments; values are paths in config_roots.

---

##### `projects`<sup>Optional</sup> <a name="projects" id="mise-projen.Monorepo.property.projects"></a>

```typescript
public readonly projects: {[ key: string ]: MonorepoProjects};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.MonorepoProjects">MonorepoProjects</a>}

Explicit additions, removals, and overrides applied to provider-inferred workspace projects.

---

##### `taskDefaults`<sup>Optional</sup> <a name="taskDefaults" id="mise-projen.Monorepo.property.taskDefaults"></a>

```typescript
public readonly taskDefaults: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

Task defaults applied by task name across inferred and explicit workspace projects.

---

### MonorepoProjects <a name="MonorepoProjects" id="mise-projen.MonorepoProjects"></a>

Changes to the workspace project with this ID, or a new project when the ID is new.

#### Initializer <a name="Initializer" id="mise-projen.MonorepoProjects.Initializer"></a>

```typescript
import { MonorepoProjects } from 'mise-projen'

const monorepoProjects: MonorepoProjects = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MonorepoProjects.property.depends">depends</a></code> | <code>string[]</code> | Replace the complete provider-inferred dependency set. |
| <code><a href="#mise-projen.MonorepoProjects.property.dependsAdd">dependsAdd</a></code> | <code>string[]</code> | Add dependency edges after an optional depends replacement. |
| <code><a href="#mise-projen.MonorepoProjects.property.dependsRemove">dependsRemove</a></code> | <code>string[]</code> | Remove dependency edges after an optional depends replacement. |
| <code><a href="#mise-projen.MonorepoProjects.property.metadata">metadata</a></code> | <code>{[ key: string ]: string}</code> | Replace provider-inferred project metadata. |
| <code><a href="#mise-projen.MonorepoProjects.property.remove">remove</a></code> | <code>boolean</code> | Remove this project and every dependency edge connected to it. |
| <code><a href="#mise-projen.MonorepoProjects.property.root">root</a></code> | <code>string</code> | Add the project at this workspace-relative root or replace its inferred root. |

---

##### `depends`<sup>Optional</sup> <a name="depends" id="mise-projen.MonorepoProjects.property.depends"></a>

```typescript
public readonly depends: string[];
```

- *Type:* string[]

Replace the complete provider-inferred dependency set.

---

##### `dependsAdd`<sup>Optional</sup> <a name="dependsAdd" id="mise-projen.MonorepoProjects.property.dependsAdd"></a>

```typescript
public readonly dependsAdd: string[];
```

- *Type:* string[]

Add dependency edges after an optional depends replacement.

---

##### `dependsRemove`<sup>Optional</sup> <a name="dependsRemove" id="mise-projen.MonorepoProjects.property.dependsRemove"></a>

```typescript
public readonly dependsRemove: string[];
```

- *Type:* string[]

Remove dependency edges after an optional depends replacement.

---

##### `metadata`<sup>Optional</sup> <a name="metadata" id="mise-projen.MonorepoProjects.property.metadata"></a>

```typescript
public readonly metadata: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

Replace provider-inferred project metadata.

---

##### `remove`<sup>Optional</sup> <a name="remove" id="mise-projen.MonorepoProjects.property.remove"></a>

```typescript
public readonly remove: boolean;
```

- *Type:* boolean

Remove this project and every dependency edge connected to it.

---

##### `root`<sup>Optional</sup> <a name="root" id="mise-projen.MonorepoProjects.property.root"></a>

```typescript
public readonly root: string;
```

- *Type:* string

Add the project at this workspace-relative root or replace its inferred root.

---

### Settings <a name="Settings" id="mise-projen.Settings"></a>

#### Initializer <a name="Initializer" id="mise-projen.Settings.Initializer"></a>

```typescript
import { Settings } from 'mise-projen'

const settings: Settings = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.Settings.property.activateAggressive">activateAggressive</a></code> | <code>boolean</code> | Keep mise's tool directories ahead of `PATH` entries added after `mise activate`. |
| <code><a href="#mise-projen.Settings.property.activateShims">activateShims</a></code> | <code>boolean</code> | Let `mise activate` add the shims directories to `PATH` for auto-install and lazy tools. |
| <code><a href="#mise-projen.Settings.property.age">age</a></code> | <code><a href="#mise-projen.SettingsAge">SettingsAge</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.allCompile">allCompile</a></code> | <code>boolean</code> | Compile Node.js, Python, Ruby and Erlang from source instead of using precompiled builds. |
| <code><a href="#mise-projen.Settings.property.alwaysKeepDownload">alwaysKeepDownload</a></code> | <code>boolean</code> | [deprecated] Keep downloaded archives and sources after installing, for debugging. |
| <code><a href="#mise-projen.Settings.property.alwaysKeepInstall">alwaysKeepInstall</a></code> | <code>boolean</code> | Keep a failed installation's partial install directory and downloads, for debugging. |
| <code><a href="#mise-projen.Settings.property.aqua">aqua</a></code> | <code><a href="#mise-projen.SettingsAqua">SettingsAqua</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.arch">arch</a></code> | <code>string</code> | Architecture of the precompiled binaries mise downloads. |
| <code><a href="#mise-projen.Settings.property.asdfCompat">asdfCompat</a></code> | <code>boolean</code> | Write `.tool-versions` files that asdf can read, with exact versions. |
| <code><a href="#mise-projen.Settings.property.autoEnv">autoEnv</a></code> | <code>boolean</code> | Automatically enable platform config environments (unix, {os}, Linux distro family, wsl, {os}-{arch}). |
| <code><a href="#mise-projen.Settings.property.autoInstall">autoInstall</a></code> | <code>boolean</code> | Install missing tools automatically when a command needs them. |
| <code><a href="#mise-projen.Settings.property.autoInstallDisableTools">autoInstallDisableTools</a></code> | <code>string[]</code> | Tools that automatic installs skip, such as `node`. |
| <code><a href="#mise-projen.Settings.property.autoUpdate">autoUpdate</a></code> | <code>boolean</code> | [deprecated] Old name for `self_update.auto`. |
| <code><a href="#mise-projen.Settings.property.autoUpdateCheckDuration">autoUpdateCheckDuration</a></code> | <code>string</code> | [deprecated] Old name for `self_update.check_duration`. |
| <code><a href="#mise-projen.Settings.property.cachePruneAge">cachePruneAge</a></code> | <code>string</code> | Delete cache files that have not been accessed for this long. |
| <code><a href="#mise-projen.Settings.property.cargo">cargo</a></code> | <code><a href="#mise-projen.SettingsCargo">SettingsCargo</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.cd">cd</a></code> | <code>string</code> | Directory to change to after mise starts. |
| <code><a href="#mise-projen.Settings.property.ceilingPaths">ceilingPaths</a></code> | <code>string[]</code> | Directories where mise stops searching parent directories for config files. |
| <code><a href="#mise-projen.Settings.property.ci">ci</a></code> | <code>boolean</code> | Behave as in CI, which answers yes to confirmation prompts; |
| <code><a href="#mise-projen.Settings.property.color">color</a></code> | <code>boolean</code> | Use color in mise's terminal output. |
| <code><a href="#mise-projen.Settings.property.colorTheme">colorTheme</a></code> | <code><a href="#mise-projen.SettingsColorTheme">SettingsColorTheme</a></code> | Color theme for interactive prompts, such as the task picker in `mise run`. |
| <code><a href="#mise-projen.Settings.property.conda">conda</a></code> | <code><a href="#mise-projen.SettingsConda">SettingsConda</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.debug">debug</a></code> | <code>boolean</code> | Set the log level to debug. |
| <code><a href="#mise-projen.Settings.property.defaultConfigFilename">defaultConfigFilename</a></code> | <code>string</code> | Extra project config filename mise reads, and the name it gives new config files. |
| <code><a href="#mise-projen.Settings.property.defaultToolVersionsFilename">defaultToolVersionsFilename</a></code> | <code>string</code> | Extra filename mise reads as a `.tool-versions` file. |
| <code><a href="#mise-projen.Settings.property.deps">deps</a></code> | <code><a href="#mise-projen.SettingsDeps">SettingsDeps</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.disableBackends">disableBackends</a></code> | <code>string[]</code> | Backends mise ignores when resolving and installing tools, such as `asdf` or `pypi`. |
| <code><a href="#mise-projen.Settings.property.disableDefaultRegistry">disableDefaultRegistry</a></code> | <code>boolean</code> | Stop mapping short names such as `php` to the asdf and vfox plugins listed in the registry. |
| <code><a href="#mise-projen.Settings.property.disableHints">disableHints</a></code> | <code>string[]</code> | Hints to stop showing, by ID; |
| <code><a href="#mise-projen.Settings.property.disableTools">disableTools</a></code> | <code>string[]</code> | Tools mise ignores even when a config file lists them. |
| <code><a href="#mise-projen.Settings.property.disableUpdateWarning">disableUpdateWarning</a></code> | <code>boolean</code> | Suppress warnings when a newer mise version is available. |
| <code><a href="#mise-projen.Settings.property.dotfiles">dotfiles</a></code> | <code><a href="#mise-projen.SettingsDotfiles">SettingsDotfiles</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.dotnet">dotnet</a></code> | <code><a href="#mise-projen.SettingsDotnet">SettingsDotnet</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.downloadCache">downloadCache</a></code> | <code>boolean</code> | Reuse finished downloads instead of fetching them again. |
| <code><a href="#mise-projen.Settings.property.downloadCacheMaxSize">downloadCacheMaxSize</a></code> | <code>string</code> | Maximum total size of the download cache, such as `500MB` or `10GiB`. |
| <code><a href="#mise-projen.Settings.property.enableBackends">enableBackends</a></code> | <code>string[]</code> | Allowlist of backends mise may resolve and install tools with, such as `core` or `aqua`. |
| <code><a href="#mise-projen.Settings.property.enableTools">enableTools</a></code> | <code>string[]</code> | Allowlist of configured tools mise uses; |
| <code><a href="#mise-projen.Settings.property.env">env</a></code> | <code>string[]</code> | Config environments to load, such as `development` for `mise.development.toml`. |
| <code><a href="#mise-projen.Settings.property.envCache">envCache</a></code> | <code>boolean</code> | [experimental] Cache computed environments on disk for nested mise commands. |
| <code><a href="#mise-projen.Settings.property.envCacheRedacted">envCacheRedacted</a></code> | <code>boolean</code> | [experimental] Let the environment cache hold values marked `redact = true`. |
| <code><a href="#mise-projen.Settings.property.envCacheTtl">envCacheTtl</a></code> | <code>string</code> | How long a cached environment stays valid. |
| <code><a href="#mise-projen.Settings.property.envConfD">envConfD</a></code> | <code>boolean</code> | Enable environment-specific filenames in conf.d directories. |
| <code><a href="#mise-projen.Settings.property.envFile">envFile</a></code> | <code>string[]</code> | Dotenv file names to load from the current directory and each parent directory. |
| <code><a href="#mise-projen.Settings.property.envSets">envSets</a></code> | <code>{[ key: string ]: string[]}</code> | Named sets of config environments, which `env` and `-E` can name. |
| <code><a href="#mise-projen.Settings.property.envShellExpand">envShellExpand</a></code> | <code>boolean</code> | Expand shell-style variables such as `$FOO` and `${BAR:-default}` in `[env]` values. |
| <code><a href="#mise-projen.Settings.property.erlang">erlang</a></code> | <code><a href="#mise-projen.SettingsErlang">SettingsErlang</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.execAutoInstall">execAutoInstall</a></code> | <code>boolean</code> | Install missing tools automatically when you run `mise exec`. |
| <code><a href="#mise-projen.Settings.property.experimental">experimental</a></code> | <code>boolean</code> | Enable experimental features, which may change or be removed in any release. |
| <code><a href="#mise-projen.Settings.property.extraCaCerts">extraCaCerts</a></code> | <code>string</code> | PEM bundle of CA certificates mise trusts in addition to its usual roots. |
| <code><a href="#mise-projen.Settings.property.extractMaxRatio">extractMaxRatio</a></code> | <code>number</code> | How many times its own size a downloaded archive or compressed file may unpack to. |
| <code><a href="#mise-projen.Settings.property.fetchRemoteVersionsCache">fetchRemoteVersionsCache</a></code> | <code>string</code> | How long a tool's cached list of available versions stays fresh. |
| <code><a href="#mise-projen.Settings.property.fetchRemoteVersionsTimeout">fetchRemoteVersionsTimeout</a></code> | <code>string</code> | Timeout for looking up a tool's available versions. |
| <code><a href="#mise-projen.Settings.property.forgejo">forgejo</a></code> | <code><a href="#mise-projen.SettingsForgejo">SettingsForgejo</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.github">github</a></code> | <code><a href="#mise-projen.SettingsGithub">SettingsGithub</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.githubAttestations">githubAttestations</a></code> | <code>boolean</code> | Verify GitHub artifact attestations for downloads whose publisher provides them. |
| <code><a href="#mise-projen.Settings.property.githubRelay">githubRelay</a></code> | <code><a href="#mise-projen.SettingsGithubRelay">SettingsGithubRelay</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.gitlab">gitlab</a></code> | <code><a href="#mise-projen.SettingsGitlab">SettingsGitlab</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.gix">gix</a></code> | <code>boolean</code> | Clone Git repositories with the built-in gix library instead of running `git`. |
| <code><a href="#mise-projen.Settings.property.globalConfigFile">globalConfigFile</a></code> | <code>string</code> | One file to use as the global config instead of the config files in `~/.config/mise`. |
| <code><a href="#mise-projen.Settings.property.globalConfigRoot">globalConfigRoot</a></code> | <code>string</code> | Directory used as `config_root` for the global config, such as for `{{config_root}}` in templates. |
| <code><a href="#mise-projen.Settings.property.go">go</a></code> | <code><a href="#mise-projen.SettingsGo">SettingsGo</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.goDefaultPackagesFile">goDefaultPackagesFile</a></code> | <code>string</code> | File listing Go packages to install with every Go version. |
| <code><a href="#mise-projen.Settings.property.goDownloadMirror">goDownloadMirror</a></code> | <code>string</code> | Base URL that mise downloads Go archives and their checksums from. |
| <code><a href="#mise-projen.Settings.property.goRepo">goRepo</a></code> | <code>string</code> | Git repository mise lists Go versions from. |
| <code><a href="#mise-projen.Settings.property.goSetGobin">goSetGobin</a></code> | <code>boolean</code> | Set `GOBIN` so `go install` puts binaries in the active Go version's directory. |
| <code><a href="#mise-projen.Settings.property.goSetGopath">goSetGopath</a></code> | <code>boolean</code> | [deprecated] Set `GOPATH` to the `packages` directory inside the active Go install. |
| <code><a href="#mise-projen.Settings.property.goSetGoroot">goSetGoroot</a></code> | <code>boolean</code> | Set `GOROOT` to the active Go version's install directory. |
| <code><a href="#mise-projen.Settings.property.goSkipChecksum">goSkipChecksum</a></code> | <code>boolean</code> | Skip SHA-256 verification of Go downloads. |
| <code><a href="#mise-projen.Settings.property.gpgVerify">gpgVerify</a></code> | <code>boolean</code> | Verify OpenPGP signatures of Node.js and Swift downloads. |
| <code><a href="#mise-projen.Settings.property.history">history</a></code> | <code><a href="#mise-projen.SettingsHistory">SettingsHistory</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.hookEnv">hookEnv</a></code> | <code><a href="#mise-projen.SettingsHookEnv">SettingsHookEnv</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.http">http</a></code> | <code><a href="#mise-projen.SettingsHttp">SettingsHttp</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.httpDownloadTimeout">httpDownloadTimeout</a></code> | <code>string</code> | Total time allowed to download one file, including retries. |
| <code><a href="#mise-projen.Settings.property.httpRetries">httpRetries</a></code> | <code>number</code> | Number of retries after a transient HTTP failure. |
| <code><a href="#mise-projen.Settings.property.httpTimeout">httpTimeout</a></code> | <code>string</code> | Timeout for connecting or waiting between reads during HTTP requests. |
| <code><a href="#mise-projen.Settings.property.idiomaticVersionFile">idiomaticVersionFile</a></code> | <code>boolean</code> | [deprecated] No effect; |
| <code><a href="#mise-projen.Settings.property.idiomaticVersionFileDisableFiles">idiomaticVersionFileDisableFiles</a></code> | <code>string[]</code> | Idiomatic version files to ignore for one tool, as `tool:filename` pairs. |
| <code><a href="#mise-projen.Settings.property.idiomaticVersionFileDisableTools">idiomaticVersionFileDisableTools</a></code> | <code>string[]</code> | [deprecated] No effect; |
| <code><a href="#mise-projen.Settings.property.idiomaticVersionFileEnableTools">idiomaticVersionFileEnableTools</a></code> | <code>string[]</code> | Tools that read idiomatic version files such as `.node-version` or `.ruby-version`. |
| <code><a href="#mise-projen.Settings.property.ignoredConfigPaths">ignoredConfigPaths</a></code> | <code>string[]</code> | Config files and directories mise does not load. |
| <code><a href="#mise-projen.Settings.property.installBefore">installBefore</a></code> | <code>string</code> | [deprecated] Install only versions released before this date; |
| <code><a href="#mise-projen.Settings.property.installLayout">installLayout</a></code> | <code><a href="#mise-projen.SettingsInstallLayout">SettingsInstallLayout</a></code> | [experimental] Name installations by what they are (`identity`) instead of `installs/<tool>/<version>` (`legacy`). |
| <code><a href="#mise-projen.Settings.property.ipv4Only">ipv4Only</a></code> | <code>boolean</code> | Connect to remote hosts over IPv4 only. |
| <code><a href="#mise-projen.Settings.property.java">java</a></code> | <code><a href="#mise-projen.SettingsJava">SettingsJava</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.jobs">jobs</a></code> | <code>number</code> | How many jobs to run concurrently such as tool installs. |
| <code><a href="#mise-projen.Settings.property.legacyVersionFile">legacyVersionFile</a></code> | <code>boolean</code> | [deprecated] No effect; |
| <code><a href="#mise-projen.Settings.property.legacyVersionFileDisableTools">legacyVersionFileDisableTools</a></code> | <code>string[]</code> | [deprecated] No effect; |
| <code><a href="#mise-projen.Settings.property.libc">libc</a></code> | <code><a href="#mise-projen.SettingsLibc">SettingsLibc</a></code> | Libc build to install on Linux when a tool publishes both glibc and musl builds. |
| <code><a href="#mise-projen.Settings.property.libgit2">libgit2</a></code> | <code>boolean</code> | Clone Git repositories with the built-in gix library instead of running `git`; |
| <code><a href="#mise-projen.Settings.property.locked">locked</a></code> | <code>boolean</code> | Require tool versions and download URLs to come from the lockfile. |
| <code><a href="#mise-projen.Settings.property.lockedRequireChecksum">lockedRequireChecksum</a></code> | <code>boolean</code> | Make locked mode fail when the lockfile has no checksum for a download. |
| <code><a href="#mise-projen.Settings.property.lockedScopes">lockedScopes</a></code> | <code><a href="#mise-projen.SettingsLockedScopes">SettingsLockedScopes</a>[]</code> | Config scopes where invocation-wide locked mode is enforced. |
| <code><a href="#mise-projen.Settings.property.lockedVerifyProvenance">lockedVerifyProvenance</a></code> | <code>boolean</code> | Re-verify provenance at install time even when the lockfile already records it. |
| <code><a href="#mise-projen.Settings.property.lockfile">lockfile</a></code> | <code>boolean</code> | Create, read and update `mise.lock` lockfiles for tool versions. |
| <code><a href="#mise-projen.Settings.property.lockfileAutoPrune">lockfileAutoPrune</a></code> | <code>boolean</code> | Remove lockfile tools that are absent from the active configuration. |
| <code><a href="#mise-projen.Settings.property.lockfileIdiomaticVersionFiles">lockfileIdiomaticVersionFiles</a></code> | <code>boolean</code> | Lock tools whose version comes from an idiomatic version file. |
| <code><a href="#mise-projen.Settings.property.lockfileMode">lockfileMode</a></code> | <code><a href="#mise-projen.SettingsLockfileMode">SettingsLockfileMode</a></code> | How lockfiles are written: rebuilt from the current requests, or entry by entry. |
| <code><a href="#mise-projen.Settings.property.lockfilePlatforms">lockfilePlatforms</a></code> | <code>string[]</code> | Platforms to resolve lockfile URLs and checksums for. |
| <code><a href="#mise-projen.Settings.property.logLevel">logLevel</a></code> | <code><a href="#mise-projen.SettingsLogLevel">SettingsLogLevel</a></code> | Log level for mise's own output. |
| <code><a href="#mise-projen.Settings.property.minimumReleaseAge">minimumReleaseAge</a></code> | <code>string</code> | Skip versions published more recently than this duration or date. |
| <code><a href="#mise-projen.Settings.property.minimumReleaseAgeExcludes">minimumReleaseAgeExcludes</a></code> | <code>string[]</code> | Tools and backends that the configured and default `minimum_release_age` do not apply to. |
| <code><a href="#mise-projen.Settings.property.netrc">netrc</a></code> | <code>boolean</code> | Use a netrc file for HTTP Basic authentication. |
| <code><a href="#mise-projen.Settings.property.netrcFile">netrcFile</a></code> | <code>string</code> | Path of the netrc file to use instead of `~/.netrc` (`%USERPROFILE%\_netrc` on Windows). |
| <code><a href="#mise-projen.Settings.property.nix">nix</a></code> | <code><a href="#mise-projen.SettingsNix">SettingsNix</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.node">node</a></code> | <code><a href="#mise-projen.SettingsNode">SettingsNode</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.noEnv">noEnv</a></code> | <code>boolean</code> | Do not load environment variables from config files. |
| <code><a href="#mise-projen.Settings.property.noHooks">noHooks</a></code> | <code>boolean</code> | Do not execute hooks from config files. |
| <code><a href="#mise-projen.Settings.property.notFoundAutoInstall">notFoundAutoInstall</a></code> | <code>boolean</code> | Install the tool that provides a command when your shell cannot find that command. |
| <code><a href="#mise-projen.Settings.property.notFoundAutoInstallRegistry">notFoundAutoInstallRegistry</a></code> | <code>boolean</code> | Install an unconfigured tool when exactly one registry entry provides a command your shell cannot find. |
| <code><a href="#mise-projen.Settings.property.notFoundSystemFallback">notFoundSystemFallback</a></code> | <code>boolean</code> | Let a shim run a same-named executable from elsewhere on `PATH` when mise cannot resolve the tool. |
| <code><a href="#mise-projen.Settings.property.npm">npm</a></code> | <code><a href="#mise-projen.SettingsNpm">SettingsNpm</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.oci">oci</a></code> | <code><a href="#mise-projen.SettingsOci">SettingsOci</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.offline">offline</a></code> | <code>boolean</code> | Block every HTTP request, so mise uses only installed tools and cached data. |
| <code><a href="#mise-projen.Settings.property.os">os</a></code> | <code>string</code> | Operating system of the precompiled binaries mise downloads. |
| <code><a href="#mise-projen.Settings.property.otel">otel</a></code> | <code><a href="#mise-projen.SettingsOtel">SettingsOtel</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.overrideConfigFilenames">overrideConfigFilenames</a></code> | <code>string[]</code> | Project config filenames that mise looks for instead of `mise.toml`, `.mise.toml` and the other standard names. |
| <code><a href="#mise-projen.Settings.property.overrideToolVersionsFilenames">overrideToolVersionsFilenames</a></code> | <code>string[]</code> | Filenames that mise reads as `.tool-versions` files instead of `.tool-versions`. |
| <code><a href="#mise-projen.Settings.property.packslip">packslip</a></code> | <code><a href="#mise-projen.SettingsPackslip">SettingsPackslip</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.paranoid">paranoid</a></code> | <code>any</code> | Turn on paranoid mode: `true` for every protection, or a list of categories (`config`, `env_files`, `plugins`, `provenance`) for only those. |
| <code><a href="#mise-projen.Settings.property.pin">pin</a></code> | <code>boolean</code> | Make `mise use` and `mise upgrade --bump` write the resolved version, such as `24.14.0` for `node@24`, instead of the requested one. |
| <code><a href="#mise-projen.Settings.property.pipx">pipx</a></code> | <code><a href="#mise-projen.SettingsPipx">SettingsPipx</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.pluginAutoupdateLastCheckDuration">pluginAutoupdateLastCheckDuration</a></code> | <code>string</code> | [deprecated] Has no effect; |
| <code><a href="#mise-projen.Settings.property.preferOffline">preferOffline</a></code> | <code>boolean</code> | Use cached version lists instead of fetching new ones, and go to the network only when nothing is cached. |
| <code><a href="#mise-projen.Settings.property.prereleases">prereleases</a></code> | <code>boolean</code> | Include prereleases in `mise ls-remote`, `latest` and prefix matching for every tool. |
| <code><a href="#mise-projen.Settings.property.profile">profile</a></code> | <code>string</code> | Older name for the `env` setting; |
| <code><a href="#mise-projen.Settings.property.prompt">prompt</a></code> | <code>boolean</code> | Allow mise to ask interactive questions. |
| <code><a href="#mise-projen.Settings.property.provenanceApiFailuresFatal">provenanceApiFailuresFatal</a></code> | <code>boolean</code> | Fail an install when a provenance API, such as GitHub's attestation API, cannot be reached or queried, except for a GitHub workflow artifact that mise.lock pins. |
| <code><a href="#mise-projen.Settings.property.prune">prune</a></code> | <code><a href="#mise-projen.SettingsPrune">SettingsPrune</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.pypi">pypi</a></code> | <code><a href="#mise-projen.SettingsPypi">SettingsPypi</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.python">python</a></code> | <code><a href="#mise-projen.SettingsPython">SettingsPython</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.quiet">quiet</a></code> | <code>boolean</code> | Hide mise's own non-error messages, such as progress and task headers; |
| <code><a href="#mise-projen.Settings.property.raw">raw</a></code> | <code>boolean</code> | Connect tasks and install commands directly to the terminal's stdin, stdout and stderr. |
| <code><a href="#mise-projen.Settings.property.registryCacheTtl">registryCacheTtl</a></code> | <code>string</code> | How long a downloaded mise registry stays fresh when `registry_floating` is on. |
| <code><a href="#mise-projen.Settings.property.registryFloating">registryFloating</a></code> | <code>boolean</code> | Use the latest released mise registry and the current aqua registry, not only the copies built into mise. |
| <code><a href="#mise-projen.Settings.property.ruby">ruby</a></code> | <code><a href="#mise-projen.SettingsRuby">SettingsRuby</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.rust">rust</a></code> | <code><a href="#mise-projen.SettingsRust">SettingsRust</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.safe">safe</a></code> | <code>boolean</code> | Load project config without letting it run code or change the environment, for automation that reads untrusted config. |
| <code><a href="#mise-projen.Settings.property.sandbox">sandbox</a></code> | <code><a href="#mise-projen.SettingsSandbox">SettingsSandbox</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.selfUpdate">selfUpdate</a></code> | <code><a href="#mise-projen.SettingsSelfUpdate">SettingsSelfUpdate</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.sharedInstallDirs">sharedInstallDirs</a></code> | <code>string[]</code> | Extra read-only directories that mise searches for installed tool versions. |
| <code><a href="#mise-projen.Settings.property.shims">shims</a></code> | <code><a href="#mise-projen.SettingsShims">SettingsShims</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.shimsDir">shimsDir</a></code> | <code>string</code> | Directory where mise writes user shims. |
| <code><a href="#mise-projen.Settings.property.silent">silent</a></code> | <code>boolean</code> | Hide all output from `mise run` and `mise watch`, including what tasks print, except errors; |
| <code><a href="#mise-projen.Settings.property.skills">skills</a></code> | <code><a href="#mise-projen.SettingsSkills">SettingsSkills</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.slsa">slsa</a></code> | <code>boolean</code> | Verify SLSA provenance of downloads whose publisher provides it. |
| <code><a href="#mise-projen.Settings.property.sops">sops</a></code> | <code><a href="#mise-projen.SettingsSops">SettingsSops</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.spm">spm</a></code> | <code><a href="#mise-projen.SettingsSpm">SettingsSpm</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.status">status</a></code> | <code><a href="#mise-projen.SettingsStatus">SettingsStatus</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.swift">swift</a></code> | <code><a href="#mise-projen.SettingsSwift">SettingsSwift</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.systemConfigFile">systemConfigFile</a></code> | <code>string</code> | One file to use as the system config instead of the config files in `/etc/mise`. |
| <code><a href="#mise-projen.Settings.property.systemDeps">systemDeps</a></code> | <code><a href="#mise-projen.SettingsSystemDeps">SettingsSystemDeps</a></code> | What mise does when a plugin's declared system dependencies are missing before it installs a tool. |
| <code><a href="#mise-projen.Settings.property.systemInstallsDir">systemInstallsDir</a></code> | <code>string</code> | Directory that `mise install --system` installs into. |
| <code><a href="#mise-projen.Settings.property.systemPackages">systemPackages</a></code> | <code><a href="#mise-projen.SettingsSystemPackages">SettingsSystemPackages</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.systemShimsDir">systemShimsDir</a></code> | <code>string</code> | Directory where `mise reshim --system` writes shims for system installs. |
| <code><a href="#mise-projen.Settings.property.task">task</a></code> | <code><a href="#mise-projen.SettingsTask">SettingsTask</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.taskDisablePaths">taskDisablePaths</a></code> | <code>string[]</code> | Deprecated alias for `task.disable_paths`. |
| <code><a href="#mise-projen.Settings.property.taskOutput">taskOutput</a></code> | <code>string</code> | Deprecated alias for `task.output`. |
| <code><a href="#mise-projen.Settings.property.taskRemoteNoCache">taskRemoteNoCache</a></code> | <code>boolean</code> | Deprecated alias for `task.remote_no_cache`. |
| <code><a href="#mise-projen.Settings.property.taskRunAutoInstall">taskRunAutoInstall</a></code> | <code>boolean</code> | Deprecated alias for `task.run_auto_install`. |
| <code><a href="#mise-projen.Settings.property.taskShowFullCmd">taskShowFullCmd</a></code> | <code>boolean</code> | Deprecated alias for `task.show_full_cmd`. |
| <code><a href="#mise-projen.Settings.property.taskSkip">taskSkip</a></code> | <code>string[]</code> | Deprecated alias for `task.skip`. |
| <code><a href="#mise-projen.Settings.property.taskSkipDepends">taskSkipDepends</a></code> | <code>boolean</code> | Deprecated alias for `task.skip_depends`. |
| <code><a href="#mise-projen.Settings.property.taskTimeout">taskTimeout</a></code> | <code>string</code> | Deprecated alias for `task.timeout`. |
| <code><a href="#mise-projen.Settings.property.taskTimings">taskTimings</a></code> | <code>boolean</code> | Deprecated alias for `task.timings`. |
| <code><a href="#mise-projen.Settings.property.teraV1">teraV1</a></code> | <code>boolean</code> | [deprecated] Render templates with Tera v1 instead of Tera v2. |
| <code><a href="#mise-projen.Settings.property.terminalProgress">terminalProgress</a></code> | <code>boolean</code> | Show install progress in the terminal window's own progress indicator, with OSC 9;4 escape sequences. |
| <code><a href="#mise-projen.Settings.property.toolRequestLimit">toolRequestLimit</a></code> | <code>number</code> | How many tool versions a config file, and the config files together, may request. |
| <code><a href="#mise-projen.Settings.property.toolUpdate">toolUpdate</a></code> | <code><a href="#mise-projen.SettingsToolUpdate">SettingsToolUpdate</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.trace">trace</a></code> | <code>boolean</code> | Set the log level to trace. |
| <code><a href="#mise-projen.Settings.property.truncate">truncate</a></code> | <code>boolean</code> | Truncate long terminal output to fit the available width. |
| <code><a href="#mise-projen.Settings.property.trustedConfigPaths">trustedConfigPaths</a></code> | <code>string[]</code> | Directories whose config files mise trusts without asking. |
| <code><a href="#mise-projen.Settings.property.unixDefaultFileShellArgs">unixDefaultFileShellArgs</a></code> | <code>string</code> | Shell that runs a file task on Unix when the task sets no `shell` and the file has no shebang or known extension. |
| <code><a href="#mise-projen.Settings.property.unixDefaultInlineShellArgs">unixDefaultInlineShellArgs</a></code> | <code>string</code> | Shell and arguments that run inline scripts on Unix, such as a task's `run`, hooks and `postinstall`. |
| <code><a href="#mise-projen.Settings.property.upgrade">upgrade</a></code> | <code><a href="#mise-projen.SettingsUpgrade">SettingsUpgrade</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.urlReplacements">urlReplacements</a></code> | <code>{[ key: string ]: string}</code> | URL patterns and replacements that mise's HTTP client applies before sending a request, for mirrors and proxies. |
| <code><a href="#mise-projen.Settings.property.useFileShellForExecutableTasks">useFileShellForExecutableTasks</a></code> | <code>boolean</code> | Run executable file tasks through a shell instead of executing them directly. |
| <code><a href="#mise-projen.Settings.property.useVersionsHost">useVersionsHost</a></code> | <code>boolean</code> | Get version lists, public GitHub release metadata and attestations from mise-versions before upstream APIs. |
| <code><a href="#mise-projen.Settings.property.useVersionsHostTrack">useVersionsHostTrack</a></code> | <code>boolean</code> | [no effect] mise no longer reports installs to mise-versions. |
| <code><a href="#mise-projen.Settings.property.verbose">verbose</a></code> | <code>boolean</code> | Show extra output, such as installation logs, and set the log level to debug; |
| <code><a href="#mise-projen.Settings.property.verifyInstalls">verifyInstalls</a></code> | <code>boolean</code> | [experimental] Record a digest of each installed tool's files in `mise.lock` and check installed tools against it. |
| <code><a href="#mise-projen.Settings.property.versionsHostExclude">versionsHostExclude</a></code> | <code>string[]</code> | GitHub repositories that never use mise-versions, such as `my-org/*`. |
| <code><a href="#mise-projen.Settings.property.windowsDefaultFileShellArgs">windowsDefaultFileShellArgs</a></code> | <code>string</code> | Shell that runs a file task on Windows when the task sets no `shell` and the file has no shebang or known extension. |
| <code><a href="#mise-projen.Settings.property.windowsDefaultInlineShellArgs">windowsDefaultInlineShellArgs</a></code> | <code>string</code> | Shell and arguments that run inline scripts on Windows, such as a task's `run`, hooks and `postinstall`. |
| <code><a href="#mise-projen.Settings.property.windowsExecutableExtensions">windowsExecutableExtensions</a></code> | <code>string[]</code> | File extensions, without the dot, that mise treats as executable on Windows. |
| <code><a href="#mise-projen.Settings.property.windowsPowershellNoProfile">windowsPowershellNoProfile</a></code> | <code>boolean</code> | Pass `-NoProfile` to the PowerShell (`pwsh` or `powershell`) that mise starts, so startup profiles are skipped. |
| <code><a href="#mise-projen.Settings.property.windowsShimMode">windowsShimMode</a></code> | <code><a href="#mise-projen.SettingsWindowsShimMode">SettingsWindowsShimMode</a></code> | How mise creates shims on Windows. |
| <code><a href="#mise-projen.Settings.property.writeTargets">writeTargets</a></code> | <code><a href="#mise-projen.SettingsWriteTargets">SettingsWriteTargets</a></code> | *No description.* |
| <code><a href="#mise-projen.Settings.property.yes">yes</a></code> | <code>boolean</code> | Answer yes to every confirmation prompt, as `--yes` does. |
| <code><a href="#mise-projen.Settings.property.zig">zig</a></code> | <code><a href="#mise-projen.SettingsZig">SettingsZig</a></code> | *No description.* |

---

##### `activateAggressive`<sup>Optional</sup> <a name="activateAggressive" id="mise-projen.Settings.property.activateAggressive"></a>

```typescript
public readonly activateAggressive: boolean;
```

- *Type:* boolean

Keep mise's tool directories ahead of `PATH` entries added after `mise activate`.

---

##### `activateShims`<sup>Optional</sup> <a name="activateShims" id="mise-projen.Settings.property.activateShims"></a>

```typescript
public readonly activateShims: boolean;
```

- *Type:* boolean

Let `mise activate` add the shims directories to `PATH` for auto-install and lazy tools.

---

##### `age`<sup>Optional</sup> <a name="age" id="mise-projen.Settings.property.age"></a>

```typescript
public readonly age: SettingsAge;
```

- *Type:* <a href="#mise-projen.SettingsAge">SettingsAge</a>

---

##### `allCompile`<sup>Optional</sup> <a name="allCompile" id="mise-projen.Settings.property.allCompile"></a>

```typescript
public readonly allCompile: boolean;
```

- *Type:* boolean

Compile Node.js, Python, Ruby and Erlang from source instead of using precompiled builds.

---

##### `alwaysKeepDownload`<sup>Optional</sup> <a name="alwaysKeepDownload" id="mise-projen.Settings.property.alwaysKeepDownload"></a>

```typescript
public readonly alwaysKeepDownload: boolean;
```

- *Type:* boolean

[deprecated] Keep downloaded archives and sources after installing, for debugging.

---

##### `alwaysKeepInstall`<sup>Optional</sup> <a name="alwaysKeepInstall" id="mise-projen.Settings.property.alwaysKeepInstall"></a>

```typescript
public readonly alwaysKeepInstall: boolean;
```

- *Type:* boolean

Keep a failed installation's partial install directory and downloads, for debugging.

---

##### `aqua`<sup>Optional</sup> <a name="aqua" id="mise-projen.Settings.property.aqua"></a>

```typescript
public readonly aqua: SettingsAqua;
```

- *Type:* <a href="#mise-projen.SettingsAqua">SettingsAqua</a>

---

##### `arch`<sup>Optional</sup> <a name="arch" id="mise-projen.Settings.property.arch"></a>

```typescript
public readonly arch: string;
```

- *Type:* string

Architecture of the precompiled binaries mise downloads.

---

##### `asdfCompat`<sup>Optional</sup> <a name="asdfCompat" id="mise-projen.Settings.property.asdfCompat"></a>

```typescript
public readonly asdfCompat: boolean;
```

- *Type:* boolean

Write `.tool-versions` files that asdf can read, with exact versions.

---

##### `autoEnv`<sup>Optional</sup> <a name="autoEnv" id="mise-projen.Settings.property.autoEnv"></a>

```typescript
public readonly autoEnv: boolean;
```

- *Type:* boolean

Automatically enable platform config environments (unix, {os}, Linux distro family, wsl, {os}-{arch}).

---

##### `autoInstall`<sup>Optional</sup> <a name="autoInstall" id="mise-projen.Settings.property.autoInstall"></a>

```typescript
public readonly autoInstall: boolean;
```

- *Type:* boolean

Install missing tools automatically when a command needs them.

---

##### `autoInstallDisableTools`<sup>Optional</sup> <a name="autoInstallDisableTools" id="mise-projen.Settings.property.autoInstallDisableTools"></a>

```typescript
public readonly autoInstallDisableTools: string[];
```

- *Type:* string[]

Tools that automatic installs skip, such as `node`.

---

##### `autoUpdate`<sup>Optional</sup> <a name="autoUpdate" id="mise-projen.Settings.property.autoUpdate"></a>

```typescript
public readonly autoUpdate: boolean;
```

- *Type:* boolean

[deprecated] Old name for `self_update.auto`.

---

##### `autoUpdateCheckDuration`<sup>Optional</sup> <a name="autoUpdateCheckDuration" id="mise-projen.Settings.property.autoUpdateCheckDuration"></a>

```typescript
public readonly autoUpdateCheckDuration: string;
```

- *Type:* string

[deprecated] Old name for `self_update.check_duration`.

---

##### `cachePruneAge`<sup>Optional</sup> <a name="cachePruneAge" id="mise-projen.Settings.property.cachePruneAge"></a>

```typescript
public readonly cachePruneAge: string;
```

- *Type:* string

Delete cache files that have not been accessed for this long.

---

##### `cargo`<sup>Optional</sup> <a name="cargo" id="mise-projen.Settings.property.cargo"></a>

```typescript
public readonly cargo: SettingsCargo;
```

- *Type:* <a href="#mise-projen.SettingsCargo">SettingsCargo</a>

---

##### `cd`<sup>Optional</sup> <a name="cd" id="mise-projen.Settings.property.cd"></a>

```typescript
public readonly cd: string;
```

- *Type:* string

Directory to change to after mise starts.

---

##### `ceilingPaths`<sup>Optional</sup> <a name="ceilingPaths" id="mise-projen.Settings.property.ceilingPaths"></a>

```typescript
public readonly ceilingPaths: string[];
```

- *Type:* string[]

Directories where mise stops searching parent directories for config files.

---

##### `ci`<sup>Optional</sup> <a name="ci" id="mise-projen.Settings.property.ci"></a>

```typescript
public readonly ci: boolean;
```

- *Type:* boolean

Behave as in CI, which answers yes to confirmation prompts;

read from the `CI` variable.

---

##### `color`<sup>Optional</sup> <a name="color" id="mise-projen.Settings.property.color"></a>

```typescript
public readonly color: boolean;
```

- *Type:* boolean

Use color in mise's terminal output.

---

##### `colorTheme`<sup>Optional</sup> <a name="colorTheme" id="mise-projen.Settings.property.colorTheme"></a>

```typescript
public readonly colorTheme: SettingsColorTheme;
```

- *Type:* <a href="#mise-projen.SettingsColorTheme">SettingsColorTheme</a>

Color theme for interactive prompts, such as the task picker in `mise run`.

---

##### `conda`<sup>Optional</sup> <a name="conda" id="mise-projen.Settings.property.conda"></a>

```typescript
public readonly conda: SettingsConda;
```

- *Type:* <a href="#mise-projen.SettingsConda">SettingsConda</a>

---

##### `debug`<sup>Optional</sup> <a name="debug" id="mise-projen.Settings.property.debug"></a>

```typescript
public readonly debug: boolean;
```

- *Type:* boolean

Set the log level to debug.

---

##### `defaultConfigFilename`<sup>Optional</sup> <a name="defaultConfigFilename" id="mise-projen.Settings.property.defaultConfigFilename"></a>

```typescript
public readonly defaultConfigFilename: string;
```

- *Type:* string

Extra project config filename mise reads, and the name it gives new config files.

---

##### `defaultToolVersionsFilename`<sup>Optional</sup> <a name="defaultToolVersionsFilename" id="mise-projen.Settings.property.defaultToolVersionsFilename"></a>

```typescript
public readonly defaultToolVersionsFilename: string;
```

- *Type:* string

Extra filename mise reads as a `.tool-versions` file.

---

##### `deps`<sup>Optional</sup> <a name="deps" id="mise-projen.Settings.property.deps"></a>

```typescript
public readonly deps: SettingsDeps;
```

- *Type:* <a href="#mise-projen.SettingsDeps">SettingsDeps</a>

---

##### `disableBackends`<sup>Optional</sup> <a name="disableBackends" id="mise-projen.Settings.property.disableBackends"></a>

```typescript
public readonly disableBackends: string[];
```

- *Type:* string[]

Backends mise ignores when resolving and installing tools, such as `asdf` or `pypi`.

---

##### `disableDefaultRegistry`<sup>Optional</sup> <a name="disableDefaultRegistry" id="mise-projen.Settings.property.disableDefaultRegistry"></a>

```typescript
public readonly disableDefaultRegistry: boolean;
```

- *Type:* boolean

Stop mapping short names such as `php` to the asdf and vfox plugins listed in the registry.

---

##### `disableHints`<sup>Optional</sup> <a name="disableHints" id="mise-projen.Settings.property.disableHints"></a>

```typescript
public readonly disableHints: string[];
```

- *Type:* string[]

Hints to stop showing, by ID;

`*` turns off every hint.

---

##### `disableTools`<sup>Optional</sup> <a name="disableTools" id="mise-projen.Settings.property.disableTools"></a>

```typescript
public readonly disableTools: string[];
```

- *Type:* string[]

Tools mise ignores even when a config file lists them.

---

##### `disableUpdateWarning`<sup>Optional</sup> <a name="disableUpdateWarning" id="mise-projen.Settings.property.disableUpdateWarning"></a>

```typescript
public readonly disableUpdateWarning: boolean;
```

- *Type:* boolean

Suppress warnings when a newer mise version is available.

---

##### `dotfiles`<sup>Optional</sup> <a name="dotfiles" id="mise-projen.Settings.property.dotfiles"></a>

```typescript
public readonly dotfiles: SettingsDotfiles;
```

- *Type:* <a href="#mise-projen.SettingsDotfiles">SettingsDotfiles</a>

---

##### `dotnet`<sup>Optional</sup> <a name="dotnet" id="mise-projen.Settings.property.dotnet"></a>

```typescript
public readonly dotnet: SettingsDotnet;
```

- *Type:* <a href="#mise-projen.SettingsDotnet">SettingsDotnet</a>

---

##### `downloadCache`<sup>Optional</sup> <a name="downloadCache" id="mise-projen.Settings.property.downloadCache"></a>

```typescript
public readonly downloadCache: boolean;
```

- *Type:* boolean

Reuse finished downloads instead of fetching them again.

---

##### `downloadCacheMaxSize`<sup>Optional</sup> <a name="downloadCacheMaxSize" id="mise-projen.Settings.property.downloadCacheMaxSize"></a>

```typescript
public readonly downloadCacheMaxSize: string;
```

- *Type:* string

Maximum total size of the download cache, such as `500MB` or `10GiB`.

---

##### `enableBackends`<sup>Optional</sup> <a name="enableBackends" id="mise-projen.Settings.property.enableBackends"></a>

```typescript
public readonly enableBackends: string[];
```

- *Type:* string[]

Allowlist of backends mise may resolve and install tools with, such as `core` or `aqua`.

---

##### `enableTools`<sup>Optional</sup> <a name="enableTools" id="mise-projen.Settings.property.enableTools"></a>

```typescript
public readonly enableTools: string[];
```

- *Type:* string[]

Allowlist of configured tools mise uses;

other tools are ignored.

---

##### `env`<sup>Optional</sup> <a name="env" id="mise-projen.Settings.property.env"></a>

```typescript
public readonly env: string[];
```

- *Type:* string[]

Config environments to load, such as `development` for `mise.development.toml`.

---

##### `envCache`<sup>Optional</sup> <a name="envCache" id="mise-projen.Settings.property.envCache"></a>

```typescript
public readonly envCache: boolean;
```

- *Type:* boolean

[experimental] Cache computed environments on disk for nested mise commands.

---

##### `envCacheRedacted`<sup>Optional</sup> <a name="envCacheRedacted" id="mise-projen.Settings.property.envCacheRedacted"></a>

```typescript
public readonly envCacheRedacted: boolean;
```

- *Type:* boolean

[experimental] Let the environment cache hold values marked `redact = true`.

---

##### `envCacheTtl`<sup>Optional</sup> <a name="envCacheTtl" id="mise-projen.Settings.property.envCacheTtl"></a>

```typescript
public readonly envCacheTtl: string;
```

- *Type:* string

How long a cached environment stays valid.

---

##### `envConfD`<sup>Optional</sup> <a name="envConfD" id="mise-projen.Settings.property.envConfD"></a>

```typescript
public readonly envConfD: boolean;
```

- *Type:* boolean

Enable environment-specific filenames in conf.d directories.

---

##### `envFile`<sup>Optional</sup> <a name="envFile" id="mise-projen.Settings.property.envFile"></a>

```typescript
public readonly envFile: string[];
```

- *Type:* string[]

Dotenv file names to load from the current directory and each parent directory.

---

##### `envSets`<sup>Optional</sup> <a name="envSets" id="mise-projen.Settings.property.envSets"></a>

```typescript
public readonly envSets: {[ key: string ]: string[]};
```

- *Type:* {[ key: string ]: string[]}

Named sets of config environments, which `env` and `-E` can name.

---

##### `envShellExpand`<sup>Optional</sup> <a name="envShellExpand" id="mise-projen.Settings.property.envShellExpand"></a>

```typescript
public readonly envShellExpand: boolean;
```

- *Type:* boolean

Expand shell-style variables such as `$FOO` and `${BAR:-default}` in `[env]` values.

---

##### `erlang`<sup>Optional</sup> <a name="erlang" id="mise-projen.Settings.property.erlang"></a>

```typescript
public readonly erlang: SettingsErlang;
```

- *Type:* <a href="#mise-projen.SettingsErlang">SettingsErlang</a>

---

##### `execAutoInstall`<sup>Optional</sup> <a name="execAutoInstall" id="mise-projen.Settings.property.execAutoInstall"></a>

```typescript
public readonly execAutoInstall: boolean;
```

- *Type:* boolean

Install missing tools automatically when you run `mise exec`.

---

##### `experimental`<sup>Optional</sup> <a name="experimental" id="mise-projen.Settings.property.experimental"></a>

```typescript
public readonly experimental: boolean;
```

- *Type:* boolean

Enable experimental features, which may change or be removed in any release.

---

##### `extraCaCerts`<sup>Optional</sup> <a name="extraCaCerts" id="mise-projen.Settings.property.extraCaCerts"></a>

```typescript
public readonly extraCaCerts: string;
```

- *Type:* string

PEM bundle of CA certificates mise trusts in addition to its usual roots.

---

##### `extractMaxRatio`<sup>Optional</sup> <a name="extractMaxRatio" id="mise-projen.Settings.property.extractMaxRatio"></a>

```typescript
public readonly extractMaxRatio: number;
```

- *Type:* number

How many times its own size a downloaded archive or compressed file may unpack to.

---

##### `fetchRemoteVersionsCache`<sup>Optional</sup> <a name="fetchRemoteVersionsCache" id="mise-projen.Settings.property.fetchRemoteVersionsCache"></a>

```typescript
public readonly fetchRemoteVersionsCache: string;
```

- *Type:* string

How long a tool's cached list of available versions stays fresh.

---

##### `fetchRemoteVersionsTimeout`<sup>Optional</sup> <a name="fetchRemoteVersionsTimeout" id="mise-projen.Settings.property.fetchRemoteVersionsTimeout"></a>

```typescript
public readonly fetchRemoteVersionsTimeout: string;
```

- *Type:* string

Timeout for looking up a tool's available versions.

---

##### `forgejo`<sup>Optional</sup> <a name="forgejo" id="mise-projen.Settings.property.forgejo"></a>

```typescript
public readonly forgejo: SettingsForgejo;
```

- *Type:* <a href="#mise-projen.SettingsForgejo">SettingsForgejo</a>

---

##### `github`<sup>Optional</sup> <a name="github" id="mise-projen.Settings.property.github"></a>

```typescript
public readonly github: SettingsGithub;
```

- *Type:* <a href="#mise-projen.SettingsGithub">SettingsGithub</a>

---

##### `githubAttestations`<sup>Optional</sup> <a name="githubAttestations" id="mise-projen.Settings.property.githubAttestations"></a>

```typescript
public readonly githubAttestations: boolean;
```

- *Type:* boolean

Verify GitHub artifact attestations for downloads whose publisher provides them.

---

##### `githubRelay`<sup>Optional</sup> <a name="githubRelay" id="mise-projen.Settings.property.githubRelay"></a>

```typescript
public readonly githubRelay: SettingsGithubRelay;
```

- *Type:* <a href="#mise-projen.SettingsGithubRelay">SettingsGithubRelay</a>

---

##### `gitlab`<sup>Optional</sup> <a name="gitlab" id="mise-projen.Settings.property.gitlab"></a>

```typescript
public readonly gitlab: SettingsGitlab;
```

- *Type:* <a href="#mise-projen.SettingsGitlab">SettingsGitlab</a>

---

##### `gix`<sup>Optional</sup> <a name="gix" id="mise-projen.Settings.property.gix"></a>

```typescript
public readonly gix: boolean;
```

- *Type:* boolean

Clone Git repositories with the built-in gix library instead of running `git`.

---

##### `globalConfigFile`<sup>Optional</sup> <a name="globalConfigFile" id="mise-projen.Settings.property.globalConfigFile"></a>

```typescript
public readonly globalConfigFile: string;
```

- *Type:* string

One file to use as the global config instead of the config files in `~/.config/mise`.

---

##### `globalConfigRoot`<sup>Optional</sup> <a name="globalConfigRoot" id="mise-projen.Settings.property.globalConfigRoot"></a>

```typescript
public readonly globalConfigRoot: string;
```

- *Type:* string

Directory used as `config_root` for the global config, such as for `{{config_root}}` in templates.

---

##### `go`<sup>Optional</sup> <a name="go" id="mise-projen.Settings.property.go"></a>

```typescript
public readonly go: SettingsGo;
```

- *Type:* <a href="#mise-projen.SettingsGo">SettingsGo</a>

---

##### `goDefaultPackagesFile`<sup>Optional</sup> <a name="goDefaultPackagesFile" id="mise-projen.Settings.property.goDefaultPackagesFile"></a>

```typescript
public readonly goDefaultPackagesFile: string;
```

- *Type:* string

File listing Go packages to install with every Go version.

---

##### `goDownloadMirror`<sup>Optional</sup> <a name="goDownloadMirror" id="mise-projen.Settings.property.goDownloadMirror"></a>

```typescript
public readonly goDownloadMirror: string;
```

- *Type:* string

Base URL that mise downloads Go archives and their checksums from.

---

##### `goRepo`<sup>Optional</sup> <a name="goRepo" id="mise-projen.Settings.property.goRepo"></a>

```typescript
public readonly goRepo: string;
```

- *Type:* string

Git repository mise lists Go versions from.

---

##### `goSetGobin`<sup>Optional</sup> <a name="goSetGobin" id="mise-projen.Settings.property.goSetGobin"></a>

```typescript
public readonly goSetGobin: boolean;
```

- *Type:* boolean

Set `GOBIN` so `go install` puts binaries in the active Go version's directory.

---

##### `goSetGopath`<sup>Optional</sup> <a name="goSetGopath" id="mise-projen.Settings.property.goSetGopath"></a>

```typescript
public readonly goSetGopath: boolean;
```

- *Type:* boolean

[deprecated] Set `GOPATH` to the `packages` directory inside the active Go install.

---

##### `goSetGoroot`<sup>Optional</sup> <a name="goSetGoroot" id="mise-projen.Settings.property.goSetGoroot"></a>

```typescript
public readonly goSetGoroot: boolean;
```

- *Type:* boolean

Set `GOROOT` to the active Go version's install directory.

---

##### `goSkipChecksum`<sup>Optional</sup> <a name="goSkipChecksum" id="mise-projen.Settings.property.goSkipChecksum"></a>

```typescript
public readonly goSkipChecksum: boolean;
```

- *Type:* boolean

Skip SHA-256 verification of Go downloads.

---

##### `gpgVerify`<sup>Optional</sup> <a name="gpgVerify" id="mise-projen.Settings.property.gpgVerify"></a>

```typescript
public readonly gpgVerify: boolean;
```

- *Type:* boolean

Verify OpenPGP signatures of Node.js and Swift downloads.

---

##### `history`<sup>Optional</sup> <a name="history" id="mise-projen.Settings.property.history"></a>

```typescript
public readonly history: SettingsHistory;
```

- *Type:* <a href="#mise-projen.SettingsHistory">SettingsHistory</a>

---

##### `hookEnv`<sup>Optional</sup> <a name="hookEnv" id="mise-projen.Settings.property.hookEnv"></a>

```typescript
public readonly hookEnv: SettingsHookEnv;
```

- *Type:* <a href="#mise-projen.SettingsHookEnv">SettingsHookEnv</a>

---

##### `http`<sup>Optional</sup> <a name="http" id="mise-projen.Settings.property.http"></a>

```typescript
public readonly http: SettingsHttp;
```

- *Type:* <a href="#mise-projen.SettingsHttp">SettingsHttp</a>

---

##### `httpDownloadTimeout`<sup>Optional</sup> <a name="httpDownloadTimeout" id="mise-projen.Settings.property.httpDownloadTimeout"></a>

```typescript
public readonly httpDownloadTimeout: string;
```

- *Type:* string

Total time allowed to download one file, including retries.

---

##### `httpRetries`<sup>Optional</sup> <a name="httpRetries" id="mise-projen.Settings.property.httpRetries"></a>

```typescript
public readonly httpRetries: number;
```

- *Type:* number

Number of retries after a transient HTTP failure.

---

##### `httpTimeout`<sup>Optional</sup> <a name="httpTimeout" id="mise-projen.Settings.property.httpTimeout"></a>

```typescript
public readonly httpTimeout: string;
```

- *Type:* string

Timeout for connecting or waiting between reads during HTTP requests.

---

##### `idiomaticVersionFile`<sup>Optional</sup> <a name="idiomaticVersionFile" id="mise-projen.Settings.property.idiomaticVersionFile"></a>

```typescript
public readonly idiomaticVersionFile: boolean;
```

- *Type:* boolean

[deprecated] No effect;

enable idiomatic version files per tool with `idiomatic_version_file_enable_tools`.

---

##### `idiomaticVersionFileDisableFiles`<sup>Optional</sup> <a name="idiomaticVersionFileDisableFiles" id="mise-projen.Settings.property.idiomaticVersionFileDisableFiles"></a>

```typescript
public readonly idiomaticVersionFileDisableFiles: string[];
```

- *Type:* string[]

Idiomatic version files to ignore for one tool, as `tool:filename` pairs.

---

##### `idiomaticVersionFileDisableTools`<sup>Optional</sup> <a name="idiomaticVersionFileDisableTools" id="mise-projen.Settings.property.idiomaticVersionFileDisableTools"></a>

```typescript
public readonly idiomaticVersionFileDisableTools: string[];
```

- *Type:* string[]

[deprecated] No effect;

idiomatic version files are off unless enabled with `idiomatic_version_file_enable_tools`.

---

##### `idiomaticVersionFileEnableTools`<sup>Optional</sup> <a name="idiomaticVersionFileEnableTools" id="mise-projen.Settings.property.idiomaticVersionFileEnableTools"></a>

```typescript
public readonly idiomaticVersionFileEnableTools: string[];
```

- *Type:* string[]

Tools that read idiomatic version files such as `.node-version` or `.ruby-version`.

---

##### `ignoredConfigPaths`<sup>Optional</sup> <a name="ignoredConfigPaths" id="mise-projen.Settings.property.ignoredConfigPaths"></a>

```typescript
public readonly ignoredConfigPaths: string[];
```

- *Type:* string[]

Config files and directories mise does not load.

---

##### `installBefore`<sup>Optional</sup> <a name="installBefore" id="mise-projen.Settings.property.installBefore"></a>

```typescript
public readonly installBefore: string;
```

- *Type:* string

[deprecated] Install only versions released before this date;

use `minimum_release_age` instead.

---

##### `installLayout`<sup>Optional</sup> <a name="installLayout" id="mise-projen.Settings.property.installLayout"></a>

```typescript
public readonly installLayout: SettingsInstallLayout;
```

- *Type:* <a href="#mise-projen.SettingsInstallLayout">SettingsInstallLayout</a>

[experimental] Name installations by what they are (`identity`) instead of `installs/<tool>/<version>` (`legacy`).

---

##### `ipv4Only`<sup>Optional</sup> <a name="ipv4Only" id="mise-projen.Settings.property.ipv4Only"></a>

```typescript
public readonly ipv4Only: boolean;
```

- *Type:* boolean

Connect to remote hosts over IPv4 only.

---

##### `java`<sup>Optional</sup> <a name="java" id="mise-projen.Settings.property.java"></a>

```typescript
public readonly java: SettingsJava;
```

- *Type:* <a href="#mise-projen.SettingsJava">SettingsJava</a>

---

##### `jobs`<sup>Optional</sup> <a name="jobs" id="mise-projen.Settings.property.jobs"></a>

```typescript
public readonly jobs: number;
```

- *Type:* number

How many jobs to run concurrently such as tool installs.

Values below 1 are treated as 1.

---

##### `legacyVersionFile`<sup>Optional</sup> <a name="legacyVersionFile" id="mise-projen.Settings.property.legacyVersionFile"></a>

```typescript
public readonly legacyVersionFile: boolean;
```

- *Type:* boolean

[deprecated] No effect;

enable idiomatic version files per tool with `idiomatic_version_file_enable_tools`.

---

##### `legacyVersionFileDisableTools`<sup>Optional</sup> <a name="legacyVersionFileDisableTools" id="mise-projen.Settings.property.legacyVersionFileDisableTools"></a>

```typescript
public readonly legacyVersionFileDisableTools: string[];
```

- *Type:* string[]

[deprecated] No effect;

idiomatic version files are off unless enabled with `idiomatic_version_file_enable_tools`.

---

##### `libc`<sup>Optional</sup> <a name="libc" id="mise-projen.Settings.property.libc"></a>

```typescript
public readonly libc: SettingsLibc;
```

- *Type:* <a href="#mise-projen.SettingsLibc">SettingsLibc</a>

Libc build to install on Linux when a tool publishes both glibc and musl builds.

---

##### `libgit2`<sup>Optional</sup> <a name="libgit2" id="mise-projen.Settings.property.libgit2"></a>

```typescript
public readonly libgit2: boolean;
```

- *Type:* boolean

Clone Git repositories with the built-in gix library instead of running `git`;

same as `gix`.

---

##### `locked`<sup>Optional</sup> <a name="locked" id="mise-projen.Settings.property.locked"></a>

```typescript
public readonly locked: boolean;
```

- *Type:* boolean

Require tool versions and download URLs to come from the lockfile.

---

##### `lockedRequireChecksum`<sup>Optional</sup> <a name="lockedRequireChecksum" id="mise-projen.Settings.property.lockedRequireChecksum"></a>

```typescript
public readonly lockedRequireChecksum: boolean;
```

- *Type:* boolean

Make locked mode fail when the lockfile has no checksum for a download.

---

##### `lockedScopes`<sup>Optional</sup> <a name="lockedScopes" id="mise-projen.Settings.property.lockedScopes"></a>

```typescript
public readonly lockedScopes: SettingsLockedScopes[];
```

- *Type:* <a href="#mise-projen.SettingsLockedScopes">SettingsLockedScopes</a>[]

Config scopes where invocation-wide locked mode is enforced.

---

##### `lockedVerifyProvenance`<sup>Optional</sup> <a name="lockedVerifyProvenance" id="mise-projen.Settings.property.lockedVerifyProvenance"></a>

```typescript
public readonly lockedVerifyProvenance: boolean;
```

- *Type:* boolean

Re-verify provenance at install time even when the lockfile already records it.

---

##### `lockfile`<sup>Optional</sup> <a name="lockfile" id="mise-projen.Settings.property.lockfile"></a>

```typescript
public readonly lockfile: boolean;
```

- *Type:* boolean

Create, read and update `mise.lock` lockfiles for tool versions.

---

##### `lockfileAutoPrune`<sup>Optional</sup> <a name="lockfileAutoPrune" id="mise-projen.Settings.property.lockfileAutoPrune"></a>

```typescript
public readonly lockfileAutoPrune: boolean;
```

- *Type:* boolean

Remove lockfile tools that are absent from the active configuration.

---

##### `lockfileIdiomaticVersionFiles`<sup>Optional</sup> <a name="lockfileIdiomaticVersionFiles" id="mise-projen.Settings.property.lockfileIdiomaticVersionFiles"></a>

```typescript
public readonly lockfileIdiomaticVersionFiles: boolean;
```

- *Type:* boolean

Lock tools whose version comes from an idiomatic version file.

---

##### `lockfileMode`<sup>Optional</sup> <a name="lockfileMode" id="mise-projen.Settings.property.lockfileMode"></a>

```typescript
public readonly lockfileMode: SettingsLockfileMode;
```

- *Type:* <a href="#mise-projen.SettingsLockfileMode">SettingsLockfileMode</a>

How lockfiles are written: rebuilt from the current requests, or entry by entry.

---

##### `lockfilePlatforms`<sup>Optional</sup> <a name="lockfilePlatforms" id="mise-projen.Settings.property.lockfilePlatforms"></a>

```typescript
public readonly lockfilePlatforms: string[];
```

- *Type:* string[]

Platforms to resolve lockfile URLs and checksums for.

---

##### `logLevel`<sup>Optional</sup> <a name="logLevel" id="mise-projen.Settings.property.logLevel"></a>

```typescript
public readonly logLevel: SettingsLogLevel;
```

- *Type:* <a href="#mise-projen.SettingsLogLevel">SettingsLogLevel</a>

Log level for mise's own output.

---

##### `minimumReleaseAge`<sup>Optional</sup> <a name="minimumReleaseAge" id="mise-projen.Settings.property.minimumReleaseAge"></a>

```typescript
public readonly minimumReleaseAge: string;
```

- *Type:* string

Skip versions published more recently than this duration or date.

---

##### `minimumReleaseAgeExcludes`<sup>Optional</sup> <a name="minimumReleaseAgeExcludes" id="mise-projen.Settings.property.minimumReleaseAgeExcludes"></a>

```typescript
public readonly minimumReleaseAgeExcludes: string[];
```

- *Type:* string[]

Tools and backends that the configured and default `minimum_release_age` do not apply to.

---

##### `netrc`<sup>Optional</sup> <a name="netrc" id="mise-projen.Settings.property.netrc"></a>

```typescript
public readonly netrc: boolean;
```

- *Type:* boolean

Use a netrc file for HTTP Basic authentication.

---

##### `netrcFile`<sup>Optional</sup> <a name="netrcFile" id="mise-projen.Settings.property.netrcFile"></a>

```typescript
public readonly netrcFile: string;
```

- *Type:* string

Path of the netrc file to use instead of `~/.netrc` (`%USERPROFILE%\_netrc` on Windows).

---

##### `nix`<sup>Optional</sup> <a name="nix" id="mise-projen.Settings.property.nix"></a>

```typescript
public readonly nix: SettingsNix;
```

- *Type:* <a href="#mise-projen.SettingsNix">SettingsNix</a>

---

##### `node`<sup>Optional</sup> <a name="node" id="mise-projen.Settings.property.node"></a>

```typescript
public readonly node: SettingsNode;
```

- *Type:* <a href="#mise-projen.SettingsNode">SettingsNode</a>

---

##### `noEnv`<sup>Optional</sup> <a name="noEnv" id="mise-projen.Settings.property.noEnv"></a>

```typescript
public readonly noEnv: boolean;
```

- *Type:* boolean

Do not load environment variables from config files.

---

##### `noHooks`<sup>Optional</sup> <a name="noHooks" id="mise-projen.Settings.property.noHooks"></a>

```typescript
public readonly noHooks: boolean;
```

- *Type:* boolean

Do not execute hooks from config files.

---

##### `notFoundAutoInstall`<sup>Optional</sup> <a name="notFoundAutoInstall" id="mise-projen.Settings.property.notFoundAutoInstall"></a>

```typescript
public readonly notFoundAutoInstall: boolean;
```

- *Type:* boolean

Install the tool that provides a command when your shell cannot find that command.

---

##### `notFoundAutoInstallRegistry`<sup>Optional</sup> <a name="notFoundAutoInstallRegistry" id="mise-projen.Settings.property.notFoundAutoInstallRegistry"></a>

```typescript
public readonly notFoundAutoInstallRegistry: boolean;
```

- *Type:* boolean

Install an unconfigured tool when exactly one registry entry provides a command your shell cannot find.

---

##### `notFoundSystemFallback`<sup>Optional</sup> <a name="notFoundSystemFallback" id="mise-projen.Settings.property.notFoundSystemFallback"></a>

```typescript
public readonly notFoundSystemFallback: boolean;
```

- *Type:* boolean

Let a shim run a same-named executable from elsewhere on `PATH` when mise cannot resolve the tool.

---

##### `npm`<sup>Optional</sup> <a name="npm" id="mise-projen.Settings.property.npm"></a>

```typescript
public readonly npm: SettingsNpm;
```

- *Type:* <a href="#mise-projen.SettingsNpm">SettingsNpm</a>

---

##### `oci`<sup>Optional</sup> <a name="oci" id="mise-projen.Settings.property.oci"></a>

```typescript
public readonly oci: SettingsOci;
```

- *Type:* <a href="#mise-projen.SettingsOci">SettingsOci</a>

---

##### `offline`<sup>Optional</sup> <a name="offline" id="mise-projen.Settings.property.offline"></a>

```typescript
public readonly offline: boolean;
```

- *Type:* boolean

Block every HTTP request, so mise uses only installed tools and cached data.

---

##### `os`<sup>Optional</sup> <a name="os" id="mise-projen.Settings.property.os"></a>

```typescript
public readonly os: string;
```

- *Type:* string

Operating system of the precompiled binaries mise downloads.

---

##### `otel`<sup>Optional</sup> <a name="otel" id="mise-projen.Settings.property.otel"></a>

```typescript
public readonly otel: SettingsOtel;
```

- *Type:* <a href="#mise-projen.SettingsOtel">SettingsOtel</a>

---

##### `overrideConfigFilenames`<sup>Optional</sup> <a name="overrideConfigFilenames" id="mise-projen.Settings.property.overrideConfigFilenames"></a>

```typescript
public readonly overrideConfigFilenames: string[];
```

- *Type:* string[]

Project config filenames that mise looks for instead of `mise.toml`, `.mise.toml` and the other standard names.

---

##### `overrideToolVersionsFilenames`<sup>Optional</sup> <a name="overrideToolVersionsFilenames" id="mise-projen.Settings.property.overrideToolVersionsFilenames"></a>

```typescript
public readonly overrideToolVersionsFilenames: string[];
```

- *Type:* string[]

Filenames that mise reads as `.tool-versions` files instead of `.tool-versions`.

---

##### `packslip`<sup>Optional</sup> <a name="packslip" id="mise-projen.Settings.property.packslip"></a>

```typescript
public readonly packslip: SettingsPackslip;
```

- *Type:* <a href="#mise-projen.SettingsPackslip">SettingsPackslip</a>

---

##### `paranoid`<sup>Optional</sup> <a name="paranoid" id="mise-projen.Settings.property.paranoid"></a>

```typescript
public readonly paranoid: any;
```

- *Type:* any

Turn on paranoid mode: `true` for every protection, or a list of categories (`config`, `env_files`, `plugins`, `provenance`) for only those.

---

##### `pin`<sup>Optional</sup> <a name="pin" id="mise-projen.Settings.property.pin"></a>

```typescript
public readonly pin: boolean;
```

- *Type:* boolean

Make `mise use` and `mise upgrade --bump` write the resolved version, such as `24.14.0` for `node@24`, instead of the requested one.

---

##### `pipx`<sup>Optional</sup> <a name="pipx" id="mise-projen.Settings.property.pipx"></a>

```typescript
public readonly pipx: SettingsPipx;
```

- *Type:* <a href="#mise-projen.SettingsPipx">SettingsPipx</a>

---

##### `pluginAutoupdateLastCheckDuration`<sup>Optional</sup> <a name="pluginAutoupdateLastCheckDuration" id="mise-projen.Settings.property.pluginAutoupdateLastCheckDuration"></a>

```typescript
public readonly pluginAutoupdateLastCheckDuration: string;
```

- *Type:* string

[deprecated] Has no effect;

it was never implemented.

---

##### `preferOffline`<sup>Optional</sup> <a name="preferOffline" id="mise-projen.Settings.property.preferOffline"></a>

```typescript
public readonly preferOffline: boolean;
```

- *Type:* boolean

Use cached version lists instead of fetching new ones, and go to the network only when nothing is cached.

---

##### `prereleases`<sup>Optional</sup> <a name="prereleases" id="mise-projen.Settings.property.prereleases"></a>

```typescript
public readonly prereleases: boolean;
```

- *Type:* boolean

Include prereleases in `mise ls-remote`, `latest` and prefix matching for every tool.

---

##### `profile`<sup>Optional</sup> <a name="profile" id="mise-projen.Settings.property.profile"></a>

```typescript
public readonly profile: string;
```

- *Type:* string

Older name for the `env` setting;

use `MISE_ENV` instead.

---

##### `prompt`<sup>Optional</sup> <a name="prompt" id="mise-projen.Settings.property.prompt"></a>

```typescript
public readonly prompt: boolean;
```

- *Type:* boolean

Allow mise to ask interactive questions.

Set to `false` to make it fail instead.

---

##### `provenanceApiFailuresFatal`<sup>Optional</sup> <a name="provenanceApiFailuresFatal" id="mise-projen.Settings.property.provenanceApiFailuresFatal"></a>

```typescript
public readonly provenanceApiFailuresFatal: boolean;
```

- *Type:* boolean

Fail an install when a provenance API, such as GitHub's attestation API, cannot be reached or queried, except for a GitHub workflow artifact that mise.lock pins.

---

##### `prune`<sup>Optional</sup> <a name="prune" id="mise-projen.Settings.property.prune"></a>

```typescript
public readonly prune: SettingsPrune;
```

- *Type:* <a href="#mise-projen.SettingsPrune">SettingsPrune</a>

---

##### `pypi`<sup>Optional</sup> <a name="pypi" id="mise-projen.Settings.property.pypi"></a>

```typescript
public readonly pypi: SettingsPypi;
```

- *Type:* <a href="#mise-projen.SettingsPypi">SettingsPypi</a>

---

##### `python`<sup>Optional</sup> <a name="python" id="mise-projen.Settings.property.python"></a>

```typescript
public readonly python: SettingsPython;
```

- *Type:* <a href="#mise-projen.SettingsPython">SettingsPython</a>

---

##### `quiet`<sup>Optional</sup> <a name="quiet" id="mise-projen.Settings.property.quiet"></a>

```typescript
public readonly quiet: boolean;
```

- *Type:* boolean

Hide mise's own non-error messages, such as progress and task headers;

same as `--quiet`.

---

##### `raw`<sup>Optional</sup> <a name="raw" id="mise-projen.Settings.property.raw"></a>

```typescript
public readonly raw: boolean;
```

- *Type:* boolean

Connect tasks and install commands directly to the terminal's stdin, stdout and stderr.

---

##### `registryCacheTtl`<sup>Optional</sup> <a name="registryCacheTtl" id="mise-projen.Settings.property.registryCacheTtl"></a>

```typescript
public readonly registryCacheTtl: string;
```

- *Type:* string

How long a downloaded mise registry stays fresh when `registry_floating` is on.

---

##### `registryFloating`<sup>Optional</sup> <a name="registryFloating" id="mise-projen.Settings.property.registryFloating"></a>

```typescript
public readonly registryFloating: boolean;
```

- *Type:* boolean

Use the latest released mise registry and the current aqua registry, not only the copies built into mise.

---

##### `ruby`<sup>Optional</sup> <a name="ruby" id="mise-projen.Settings.property.ruby"></a>

```typescript
public readonly ruby: SettingsRuby;
```

- *Type:* <a href="#mise-projen.SettingsRuby">SettingsRuby</a>

---

##### `rust`<sup>Optional</sup> <a name="rust" id="mise-projen.Settings.property.rust"></a>

```typescript
public readonly rust: SettingsRust;
```

- *Type:* <a href="#mise-projen.SettingsRust">SettingsRust</a>

---

##### `safe`<sup>Optional</sup> <a name="safe" id="mise-projen.Settings.property.safe"></a>

```typescript
public readonly safe: boolean;
```

- *Type:* boolean

Load project config without letting it run code or change the environment, for automation that reads untrusted config.

---

##### `sandbox`<sup>Optional</sup> <a name="sandbox" id="mise-projen.Settings.property.sandbox"></a>

```typescript
public readonly sandbox: SettingsSandbox;
```

- *Type:* <a href="#mise-projen.SettingsSandbox">SettingsSandbox</a>

---

##### `selfUpdate`<sup>Optional</sup> <a name="selfUpdate" id="mise-projen.Settings.property.selfUpdate"></a>

```typescript
public readonly selfUpdate: SettingsSelfUpdate;
```

- *Type:* <a href="#mise-projen.SettingsSelfUpdate">SettingsSelfUpdate</a>

---

##### `sharedInstallDirs`<sup>Optional</sup> <a name="sharedInstallDirs" id="mise-projen.Settings.property.sharedInstallDirs"></a>

```typescript
public readonly sharedInstallDirs: string[];
```

- *Type:* string[]

Extra read-only directories that mise searches for installed tool versions.

---

##### `shims`<sup>Optional</sup> <a name="shims" id="mise-projen.Settings.property.shims"></a>

```typescript
public readonly shims: SettingsShims;
```

- *Type:* <a href="#mise-projen.SettingsShims">SettingsShims</a>

---

##### `shimsDir`<sup>Optional</sup> <a name="shimsDir" id="mise-projen.Settings.property.shimsDir"></a>

```typescript
public readonly shimsDir: string;
```

- *Type:* string

Directory where mise writes user shims.

---

##### `silent`<sup>Optional</sup> <a name="silent" id="mise-projen.Settings.property.silent"></a>

```typescript
public readonly silent: boolean;
```

- *Type:* boolean

Hide all output from `mise run` and `mise watch`, including what tasks print, except errors;

same as `--silent`.

---

##### `skills`<sup>Optional</sup> <a name="skills" id="mise-projen.Settings.property.skills"></a>

```typescript
public readonly skills: SettingsSkills;
```

- *Type:* <a href="#mise-projen.SettingsSkills">SettingsSkills</a>

---

##### `slsa`<sup>Optional</sup> <a name="slsa" id="mise-projen.Settings.property.slsa"></a>

```typescript
public readonly slsa: boolean;
```

- *Type:* boolean

Verify SLSA provenance of downloads whose publisher provides it.

---

##### `sops`<sup>Optional</sup> <a name="sops" id="mise-projen.Settings.property.sops"></a>

```typescript
public readonly sops: SettingsSops;
```

- *Type:* <a href="#mise-projen.SettingsSops">SettingsSops</a>

---

##### `spm`<sup>Optional</sup> <a name="spm" id="mise-projen.Settings.property.spm"></a>

```typescript
public readonly spm: SettingsSpm;
```

- *Type:* <a href="#mise-projen.SettingsSpm">SettingsSpm</a>

---

##### `status`<sup>Optional</sup> <a name="status" id="mise-projen.Settings.property.status"></a>

```typescript
public readonly status: SettingsStatus;
```

- *Type:* <a href="#mise-projen.SettingsStatus">SettingsStatus</a>

---

##### `swift`<sup>Optional</sup> <a name="swift" id="mise-projen.Settings.property.swift"></a>

```typescript
public readonly swift: SettingsSwift;
```

- *Type:* <a href="#mise-projen.SettingsSwift">SettingsSwift</a>

---

##### `systemConfigFile`<sup>Optional</sup> <a name="systemConfigFile" id="mise-projen.Settings.property.systemConfigFile"></a>

```typescript
public readonly systemConfigFile: string;
```

- *Type:* string

One file to use as the system config instead of the config files in `/etc/mise`.

---

##### `systemDeps`<sup>Optional</sup> <a name="systemDeps" id="mise-projen.Settings.property.systemDeps"></a>

```typescript
public readonly systemDeps: SettingsSystemDeps;
```

- *Type:* <a href="#mise-projen.SettingsSystemDeps">SettingsSystemDeps</a>

What mise does when a plugin's declared system dependencies are missing before it installs a tool.

---

##### `systemInstallsDir`<sup>Optional</sup> <a name="systemInstallsDir" id="mise-projen.Settings.property.systemInstallsDir"></a>

```typescript
public readonly systemInstallsDir: string;
```

- *Type:* string

Directory that `mise install --system` installs into.

---

##### `systemPackages`<sup>Optional</sup> <a name="systemPackages" id="mise-projen.Settings.property.systemPackages"></a>

```typescript
public readonly systemPackages: SettingsSystemPackages;
```

- *Type:* <a href="#mise-projen.SettingsSystemPackages">SettingsSystemPackages</a>

---

##### `systemShimsDir`<sup>Optional</sup> <a name="systemShimsDir" id="mise-projen.Settings.property.systemShimsDir"></a>

```typescript
public readonly systemShimsDir: string;
```

- *Type:* string

Directory where `mise reshim --system` writes shims for system installs.

---

##### `task`<sup>Optional</sup> <a name="task" id="mise-projen.Settings.property.task"></a>

```typescript
public readonly task: SettingsTask;
```

- *Type:* <a href="#mise-projen.SettingsTask">SettingsTask</a>

---

##### `taskDisablePaths`<sup>Optional</sup> <a name="taskDisablePaths" id="mise-projen.Settings.property.taskDisablePaths"></a>

```typescript
public readonly taskDisablePaths: string[];
```

- *Type:* string[]

Deprecated alias for `task.disable_paths`.

---

##### `taskOutput`<sup>Optional</sup> <a name="taskOutput" id="mise-projen.Settings.property.taskOutput"></a>

```typescript
public readonly taskOutput: string;
```

- *Type:* string

Deprecated alias for `task.output`.

---

##### `taskRemoteNoCache`<sup>Optional</sup> <a name="taskRemoteNoCache" id="mise-projen.Settings.property.taskRemoteNoCache"></a>

```typescript
public readonly taskRemoteNoCache: boolean;
```

- *Type:* boolean

Deprecated alias for `task.remote_no_cache`.

---

##### `taskRunAutoInstall`<sup>Optional</sup> <a name="taskRunAutoInstall" id="mise-projen.Settings.property.taskRunAutoInstall"></a>

```typescript
public readonly taskRunAutoInstall: boolean;
```

- *Type:* boolean

Deprecated alias for `task.run_auto_install`.

---

##### `taskShowFullCmd`<sup>Optional</sup> <a name="taskShowFullCmd" id="mise-projen.Settings.property.taskShowFullCmd"></a>

```typescript
public readonly taskShowFullCmd: boolean;
```

- *Type:* boolean

Deprecated alias for `task.show_full_cmd`.

---

##### `taskSkip`<sup>Optional</sup> <a name="taskSkip" id="mise-projen.Settings.property.taskSkip"></a>

```typescript
public readonly taskSkip: string[];
```

- *Type:* string[]

Deprecated alias for `task.skip`.

---

##### `taskSkipDepends`<sup>Optional</sup> <a name="taskSkipDepends" id="mise-projen.Settings.property.taskSkipDepends"></a>

```typescript
public readonly taskSkipDepends: boolean;
```

- *Type:* boolean

Deprecated alias for `task.skip_depends`.

---

##### `taskTimeout`<sup>Optional</sup> <a name="taskTimeout" id="mise-projen.Settings.property.taskTimeout"></a>

```typescript
public readonly taskTimeout: string;
```

- *Type:* string

Deprecated alias for `task.timeout`.

---

##### `taskTimings`<sup>Optional</sup> <a name="taskTimings" id="mise-projen.Settings.property.taskTimings"></a>

```typescript
public readonly taskTimings: boolean;
```

- *Type:* boolean

Deprecated alias for `task.timings`.

---

##### `teraV1`<sup>Optional</sup> <a name="teraV1" id="mise-projen.Settings.property.teraV1"></a>

```typescript
public readonly teraV1: boolean;
```

- *Type:* boolean

[deprecated] Render templates with Tera v1 instead of Tera v2.

---

##### `terminalProgress`<sup>Optional</sup> <a name="terminalProgress" id="mise-projen.Settings.property.terminalProgress"></a>

```typescript
public readonly terminalProgress: boolean;
```

- *Type:* boolean

Show install progress in the terminal window's own progress indicator, with OSC 9;4 escape sequences.

---

##### `toolRequestLimit`<sup>Optional</sup> <a name="toolRequestLimit" id="mise-projen.Settings.property.toolRequestLimit"></a>

```typescript
public readonly toolRequestLimit: number;
```

- *Type:* number

How many tool versions a config file, and the config files together, may request.

---

##### `toolUpdate`<sup>Optional</sup> <a name="toolUpdate" id="mise-projen.Settings.property.toolUpdate"></a>

```typescript
public readonly toolUpdate: SettingsToolUpdate;
```

- *Type:* <a href="#mise-projen.SettingsToolUpdate">SettingsToolUpdate</a>

---

##### `trace`<sup>Optional</sup> <a name="trace" id="mise-projen.Settings.property.trace"></a>

```typescript
public readonly trace: boolean;
```

- *Type:* boolean

Set the log level to trace.

---

##### `truncate`<sup>Optional</sup> <a name="truncate" id="mise-projen.Settings.property.truncate"></a>

```typescript
public readonly truncate: boolean;
```

- *Type:* boolean

Truncate long terminal output to fit the available width.

---

##### `trustedConfigPaths`<sup>Optional</sup> <a name="trustedConfigPaths" id="mise-projen.Settings.property.trustedConfigPaths"></a>

```typescript
public readonly trustedConfigPaths: string[];
```

- *Type:* string[]

Directories whose config files mise trusts without asking.

---

##### `unixDefaultFileShellArgs`<sup>Optional</sup> <a name="unixDefaultFileShellArgs" id="mise-projen.Settings.property.unixDefaultFileShellArgs"></a>

```typescript
public readonly unixDefaultFileShellArgs: string;
```

- *Type:* string

Shell that runs a file task on Unix when the task sets no `shell` and the file has no shebang or known extension.

---

##### `unixDefaultInlineShellArgs`<sup>Optional</sup> <a name="unixDefaultInlineShellArgs" id="mise-projen.Settings.property.unixDefaultInlineShellArgs"></a>

```typescript
public readonly unixDefaultInlineShellArgs: string;
```

- *Type:* string

Shell and arguments that run inline scripts on Unix, such as a task's `run`, hooks and `postinstall`.

---

##### `upgrade`<sup>Optional</sup> <a name="upgrade" id="mise-projen.Settings.property.upgrade"></a>

```typescript
public readonly upgrade: SettingsUpgrade;
```

- *Type:* <a href="#mise-projen.SettingsUpgrade">SettingsUpgrade</a>

---

##### `urlReplacements`<sup>Optional</sup> <a name="urlReplacements" id="mise-projen.Settings.property.urlReplacements"></a>

```typescript
public readonly urlReplacements: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

URL patterns and replacements that mise's HTTP client applies before sending a request, for mirrors and proxies.

---

##### `useFileShellForExecutableTasks`<sup>Optional</sup> <a name="useFileShellForExecutableTasks" id="mise-projen.Settings.property.useFileShellForExecutableTasks"></a>

```typescript
public readonly useFileShellForExecutableTasks: boolean;
```

- *Type:* boolean

Run executable file tasks through a shell instead of executing them directly.

---

##### `useVersionsHost`<sup>Optional</sup> <a name="useVersionsHost" id="mise-projen.Settings.property.useVersionsHost"></a>

```typescript
public readonly useVersionsHost: boolean;
```

- *Type:* boolean

Get version lists, public GitHub release metadata and attestations from mise-versions before upstream APIs.

---

##### `useVersionsHostTrack`<sup>Optional</sup> <a name="useVersionsHostTrack" id="mise-projen.Settings.property.useVersionsHostTrack"></a>

```typescript
public readonly useVersionsHostTrack: boolean;
```

- *Type:* boolean

[no effect] mise no longer reports installs to mise-versions.

---

##### `verbose`<sup>Optional</sup> <a name="verbose" id="mise-projen.Settings.property.verbose"></a>

```typescript
public readonly verbose: boolean;
```

- *Type:* boolean

Show extra output, such as installation logs, and set the log level to debug;

same as `--verbose`.

---

##### `verifyInstalls`<sup>Optional</sup> <a name="verifyInstalls" id="mise-projen.Settings.property.verifyInstalls"></a>

```typescript
public readonly verifyInstalls: boolean;
```

- *Type:* boolean

[experimental] Record a digest of each installed tool's files in `mise.lock` and check installed tools against it.

---

##### `versionsHostExclude`<sup>Optional</sup> <a name="versionsHostExclude" id="mise-projen.Settings.property.versionsHostExclude"></a>

```typescript
public readonly versionsHostExclude: string[];
```

- *Type:* string[]

GitHub repositories that never use mise-versions, such as `my-org/*`.

---

##### `windowsDefaultFileShellArgs`<sup>Optional</sup> <a name="windowsDefaultFileShellArgs" id="mise-projen.Settings.property.windowsDefaultFileShellArgs"></a>

```typescript
public readonly windowsDefaultFileShellArgs: string;
```

- *Type:* string

Shell that runs a file task on Windows when the task sets no `shell` and the file has no shebang or known extension.

---

##### `windowsDefaultInlineShellArgs`<sup>Optional</sup> <a name="windowsDefaultInlineShellArgs" id="mise-projen.Settings.property.windowsDefaultInlineShellArgs"></a>

```typescript
public readonly windowsDefaultInlineShellArgs: string;
```

- *Type:* string

Shell and arguments that run inline scripts on Windows, such as a task's `run`, hooks and `postinstall`.

---

##### `windowsExecutableExtensions`<sup>Optional</sup> <a name="windowsExecutableExtensions" id="mise-projen.Settings.property.windowsExecutableExtensions"></a>

```typescript
public readonly windowsExecutableExtensions: string[];
```

- *Type:* string[]

File extensions, without the dot, that mise treats as executable on Windows.

---

##### `windowsPowershellNoProfile`<sup>Optional</sup> <a name="windowsPowershellNoProfile" id="mise-projen.Settings.property.windowsPowershellNoProfile"></a>

```typescript
public readonly windowsPowershellNoProfile: boolean;
```

- *Type:* boolean

Pass `-NoProfile` to the PowerShell (`pwsh` or `powershell`) that mise starts, so startup profiles are skipped.

---

##### `windowsShimMode`<sup>Optional</sup> <a name="windowsShimMode" id="mise-projen.Settings.property.windowsShimMode"></a>

```typescript
public readonly windowsShimMode: SettingsWindowsShimMode;
```

- *Type:* <a href="#mise-projen.SettingsWindowsShimMode">SettingsWindowsShimMode</a>

How mise creates shims on Windows.

---

##### `writeTargets`<sup>Optional</sup> <a name="writeTargets" id="mise-projen.Settings.property.writeTargets"></a>

```typescript
public readonly writeTargets: SettingsWriteTargets;
```

- *Type:* <a href="#mise-projen.SettingsWriteTargets">SettingsWriteTargets</a>

---

##### `yes`<sup>Optional</sup> <a name="yes" id="mise-projen.Settings.property.yes"></a>

```typescript
public readonly yes: boolean;
```

- *Type:* boolean

Answer yes to every confirmation prompt, as `--yes` does.

---

##### `zig`<sup>Optional</sup> <a name="zig" id="mise-projen.Settings.property.zig"></a>

```typescript
public readonly zig: SettingsZig;
```

- *Type:* <a href="#mise-projen.SettingsZig">SettingsZig</a>

---

### SettingsAge <a name="SettingsAge" id="mise-projen.SettingsAge"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsAge.Initializer"></a>

```typescript
import { SettingsAge } from 'mise-projen'

const settingsAge: SettingsAge = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsAge.property.identityFiles">identityFiles</a></code> | <code>string[]</code> | Age identity files to try when decrypting. |
| <code><a href="#mise-projen.SettingsAge.property.keyFile">keyFile</a></code> | <code>string</code> | Age private key file used to decrypt and as the default recipient when encrypting. |
| <code><a href="#mise-projen.SettingsAge.property.sshIdentityFiles">sshIdentityFiles</a></code> | <code>string[]</code> | SSH private keys to try when decrypting age values. |
| <code><a href="#mise-projen.SettingsAge.property.strict">strict</a></code> | <code>boolean</code> | Fail when an `[env]` age value cannot be decrypted, instead of skipping it. |

---

##### `identityFiles`<sup>Optional</sup> <a name="identityFiles" id="mise-projen.SettingsAge.property.identityFiles"></a>

```typescript
public readonly identityFiles: string[];
```

- *Type:* string[]

Age identity files to try when decrypting.

---

##### `keyFile`<sup>Optional</sup> <a name="keyFile" id="mise-projen.SettingsAge.property.keyFile"></a>

```typescript
public readonly keyFile: string;
```

- *Type:* string

Age private key file used to decrypt and as the default recipient when encrypting.

---

##### `sshIdentityFiles`<sup>Optional</sup> <a name="sshIdentityFiles" id="mise-projen.SettingsAge.property.sshIdentityFiles"></a>

```typescript
public readonly sshIdentityFiles: string[];
```

- *Type:* string[]

SSH private keys to try when decrypting age values.

---

##### `strict`<sup>Optional</sup> <a name="strict" id="mise-projen.SettingsAge.property.strict"></a>

```typescript
public readonly strict: boolean;
```

- *Type:* boolean

Fail when an `[env]` age value cannot be decrypted, instead of skipping it.

---

### SettingsAqua <a name="SettingsAqua" id="mise-projen.SettingsAqua"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsAqua.Initializer"></a>

```typescript
import { SettingsAqua } from 'mise-projen'

const settingsAqua: SettingsAqua = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsAqua.property.bakedRegistry">bakedRegistry</a></code> | <code>boolean</code> | Use the aqua registry built into mise. |
| <code><a href="#mise-projen.SettingsAqua.property.cosign">cosign</a></code> | <code>boolean</code> | Verify Cosign signatures for aqua packages that declare them. |
| <code><a href="#mise-projen.SettingsAqua.property.githubAttestations">githubAttestations</a></code> | <code>boolean</code> | Verify GitHub artifact attestations for aqua packages that declare them. |
| <code><a href="#mise-projen.SettingsAqua.property.minisign">minisign</a></code> | <code>boolean</code> | Verify Minisign signatures for aqua packages that declare them. |
| <code><a href="#mise-projen.SettingsAqua.property.registries">registries</a></code> | <code>string[]</code> | Aqua registries to search, in order, before the baked-in registry. |
| <code><a href="#mise-projen.SettingsAqua.property.registryCacheTtl">registryCacheTtl</a></code> | <code>string</code> | How long a downloaded aqua registry stays fresh before mise downloads it again. |
| <code><a href="#mise-projen.SettingsAqua.property.registryUrl">registryUrl</a></code> | <code>string</code> | [deprecated] URL of one aqua registry repository to search before the baked-in registry. |
| <code><a href="#mise-projen.SettingsAqua.property.slsa">slsa</a></code> | <code>boolean</code> | Verify SLSA provenance for aqua packages that declare it. |

---

##### `bakedRegistry`<sup>Optional</sup> <a name="bakedRegistry" id="mise-projen.SettingsAqua.property.bakedRegistry"></a>

```typescript
public readonly bakedRegistry: boolean;
```

- *Type:* boolean

Use the aqua registry built into mise.

---

##### `cosign`<sup>Optional</sup> <a name="cosign" id="mise-projen.SettingsAqua.property.cosign"></a>

```typescript
public readonly cosign: boolean;
```

- *Type:* boolean

Verify Cosign signatures for aqua packages that declare them.

---

##### `githubAttestations`<sup>Optional</sup> <a name="githubAttestations" id="mise-projen.SettingsAqua.property.githubAttestations"></a>

```typescript
public readonly githubAttestations: boolean;
```

- *Type:* boolean

Verify GitHub artifact attestations for aqua packages that declare them.

---

##### `minisign`<sup>Optional</sup> <a name="minisign" id="mise-projen.SettingsAqua.property.minisign"></a>

```typescript
public readonly minisign: boolean;
```

- *Type:* boolean

Verify Minisign signatures for aqua packages that declare them.

---

##### `registries`<sup>Optional</sup> <a name="registries" id="mise-projen.SettingsAqua.property.registries"></a>

```typescript
public readonly registries: string[];
```

- *Type:* string[]

Aqua registries to search, in order, before the baked-in registry.

---

##### `registryCacheTtl`<sup>Optional</sup> <a name="registryCacheTtl" id="mise-projen.SettingsAqua.property.registryCacheTtl"></a>

```typescript
public readonly registryCacheTtl: string;
```

- *Type:* string

How long a downloaded aqua registry stays fresh before mise downloads it again.

---

##### `registryUrl`<sup>Optional</sup> <a name="registryUrl" id="mise-projen.SettingsAqua.property.registryUrl"></a>

```typescript
public readonly registryUrl: string;
```

- *Type:* string

[deprecated] URL of one aqua registry repository to search before the baked-in registry.

---

##### `slsa`<sup>Optional</sup> <a name="slsa" id="mise-projen.SettingsAqua.property.slsa"></a>

```typescript
public readonly slsa: boolean;
```

- *Type:* boolean

Verify SLSA provenance for aqua packages that declare it.

---

### SettingsCargo <a name="SettingsCargo" id="mise-projen.SettingsCargo"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsCargo.Initializer"></a>

```typescript
import { SettingsCargo } from 'mise-projen'

const settingsCargo: SettingsCargo = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsCargo.property.binstall">binstall</a></code> | <code>boolean</code> | Install Cargo tools from cargo-binstall's prebuilt binaries when cargo-binstall is installed. |
| <code><a href="#mise-projen.SettingsCargo.property.binstallNative">binstallNative</a></code> | <code>boolean</code> | Use mise's own prebuilt-binary installer for Cargo tools when cargo-binstall is not installed. |
| <code><a href="#mise-projen.SettingsCargo.property.binstallOnly">binstallOnly</a></code> | <code>boolean</code> | Require prebuilt binaries from cargo-binstall instead of falling back to `cargo install`. |
| <code><a href="#mise-projen.SettingsCargo.property.binstallQuickinstall">binstallQuickinstall</a></code> | <code>boolean</code> | Let cargo-binstall download third-party artifacts from cargo-quickinstall. |
| <code><a href="#mise-projen.SettingsCargo.property.registryName">registryName</a></code> | <code>string</code> | Cargo registry to install crates from instead of crates.io. |

---

##### `binstall`<sup>Optional</sup> <a name="binstall" id="mise-projen.SettingsCargo.property.binstall"></a>

```typescript
public readonly binstall: boolean;
```

- *Type:* boolean

Install Cargo tools from cargo-binstall's prebuilt binaries when cargo-binstall is installed.

---

##### `binstallNative`<sup>Optional</sup> <a name="binstallNative" id="mise-projen.SettingsCargo.property.binstallNative"></a>

```typescript
public readonly binstallNative: boolean;
```

- *Type:* boolean

Use mise's own prebuilt-binary installer for Cargo tools when cargo-binstall is not installed.

---

##### `binstallOnly`<sup>Optional</sup> <a name="binstallOnly" id="mise-projen.SettingsCargo.property.binstallOnly"></a>

```typescript
public readonly binstallOnly: boolean;
```

- *Type:* boolean

Require prebuilt binaries from cargo-binstall instead of falling back to `cargo install`.

---

##### `binstallQuickinstall`<sup>Optional</sup> <a name="binstallQuickinstall" id="mise-projen.SettingsCargo.property.binstallQuickinstall"></a>

```typescript
public readonly binstallQuickinstall: boolean;
```

- *Type:* boolean

Let cargo-binstall download third-party artifacts from cargo-quickinstall.

---

##### `registryName`<sup>Optional</sup> <a name="registryName" id="mise-projen.SettingsCargo.property.registryName"></a>

```typescript
public readonly registryName: string;
```

- *Type:* string

Cargo registry to install crates from instead of crates.io.

---

### SettingsConda <a name="SettingsConda" id="mise-projen.SettingsConda"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsConda.Initializer"></a>

```typescript
import { SettingsConda } from 'mise-projen'

const settingsConda: SettingsConda = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsConda.property.channel">channel</a></code> | <code>string</code> | Channel for `conda:` tools that do not set their own. |

---

##### `channel`<sup>Optional</sup> <a name="channel" id="mise-projen.SettingsConda.property.channel"></a>

```typescript
public readonly channel: string;
```

- *Type:* string

Channel for `conda:` tools that do not set their own.

---

### SettingsDeps <a name="SettingsDeps" id="mise-projen.SettingsDeps"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsDeps.Initializer"></a>

```typescript
import { SettingsDeps } from 'mise-projen'

const settingsDeps: SettingsDeps = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsDeps.property.auto">auto</a></code> | <code>boolean</code> | Run stale `[deps]` providers that have `auto = true` before `mise run` and `mise exec`. |

---

##### `auto`<sup>Optional</sup> <a name="auto" id="mise-projen.SettingsDeps.property.auto"></a>

```typescript
public readonly auto: boolean;
```

- *Type:* boolean

Run stale `[deps]` providers that have `auto = true` before `mise run` and `mise exec`.

---

### SettingsDotfiles <a name="SettingsDotfiles" id="mise-projen.SettingsDotfiles"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsDotfiles.Initializer"></a>

```typescript
import { SettingsDotfiles } from 'mise-projen'

const settingsDotfiles: SettingsDotfiles = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsDotfiles.property.defaultMode">defaultMode</a></code> | <code><a href="#mise-projen.SettingsDotfilesDefaultMode">SettingsDotfilesDefaultMode</a></code> | Mode for `[dotfiles]` entries that do not set `mode`. |
| <code><a href="#mise-projen.SettingsDotfiles.property.exclude">exclude</a></code> | <code>string[]</code> | Glob patterns of source paths to skip in every dotfiles directory mise deploys. |
| <code><a href="#mise-projen.SettingsDotfiles.property.relativeSymlinks">relativeSymlinks</a></code> | <code>boolean</code> | Create dotfile symlinks with relative targets instead of absolute ones. |
| <code><a href="#mise-projen.SettingsDotfiles.property.root">root</a></code> | <code>string</code> | Directory that holds dotfile sources for entries without a `source`. |
| <code><a href="#mise-projen.SettingsDotfiles.property.windowsSymlinks">windowsSymlinks</a></code> | <code>boolean</code> | On Windows, deploy dotfile files as symbolic links instead of copies. |

---

##### `defaultMode`<sup>Optional</sup> <a name="defaultMode" id="mise-projen.SettingsDotfiles.property.defaultMode"></a>

```typescript
public readonly defaultMode: SettingsDotfilesDefaultMode;
```

- *Type:* <a href="#mise-projen.SettingsDotfilesDefaultMode">SettingsDotfilesDefaultMode</a>

Mode for `[dotfiles]` entries that do not set `mode`.

---

##### `exclude`<sup>Optional</sup> <a name="exclude" id="mise-projen.SettingsDotfiles.property.exclude"></a>

```typescript
public readonly exclude: string[];
```

- *Type:* string[]

Glob patterns of source paths to skip in every dotfiles directory mise deploys.

---

##### `relativeSymlinks`<sup>Optional</sup> <a name="relativeSymlinks" id="mise-projen.SettingsDotfiles.property.relativeSymlinks"></a>

```typescript
public readonly relativeSymlinks: boolean;
```

- *Type:* boolean

Create dotfile symlinks with relative targets instead of absolute ones.

---

##### `root`<sup>Optional</sup> <a name="root" id="mise-projen.SettingsDotfiles.property.root"></a>

```typescript
public readonly root: string;
```

- *Type:* string

Directory that holds dotfile sources for entries without a `source`.

---

##### `windowsSymlinks`<sup>Optional</sup> <a name="windowsSymlinks" id="mise-projen.SettingsDotfiles.property.windowsSymlinks"></a>

```typescript
public readonly windowsSymlinks: boolean;
```

- *Type:* boolean

On Windows, deploy dotfile files as symbolic links instead of copies.

---

### SettingsDotnet <a name="SettingsDotnet" id="mise-projen.SettingsDotnet"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsDotnet.Initializer"></a>

```typescript
import { SettingsDotnet } from 'mise-projen'

const settingsDotnet: SettingsDotnet = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsDotnet.property.cliTelemetryOptout">cliTelemetryOptout</a></code> | <code>boolean</code> | Set `DOTNET_CLI_TELEMETRY_OPTOUT` to opt out of .NET CLI telemetry. |
| <code><a href="#mise-projen.SettingsDotnet.property.dotnetRoot">dotnetRoot</a></code> | <code>string</code> | Shared directory that every .NET SDK version installs into. |
| <code><a href="#mise-projen.SettingsDotnet.property.isolated">isolated</a></code> | <code>boolean</code> | Install each .NET SDK version in its own isolated directory. |
| <code><a href="#mise-projen.SettingsDotnet.property.packageFlags">packageFlags</a></code> | <code>string[]</code> | [deprecated] Flags for every `dotnet:` tool; |
| <code><a href="#mise-projen.SettingsDotnet.property.registryUrl">registryUrl</a></code> | <code>string</code> | NuGet service index used to discover dotnet tool versions. |

---

##### `cliTelemetryOptout`<sup>Optional</sup> <a name="cliTelemetryOptout" id="mise-projen.SettingsDotnet.property.cliTelemetryOptout"></a>

```typescript
public readonly cliTelemetryOptout: boolean;
```

- *Type:* boolean

Set `DOTNET_CLI_TELEMETRY_OPTOUT` to opt out of .NET CLI telemetry.

---

##### `dotnetRoot`<sup>Optional</sup> <a name="dotnetRoot" id="mise-projen.SettingsDotnet.property.dotnetRoot"></a>

```typescript
public readonly dotnetRoot: string;
```

- *Type:* string

Shared directory that every .NET SDK version installs into.

---

##### `isolated`<sup>Optional</sup> <a name="isolated" id="mise-projen.SettingsDotnet.property.isolated"></a>

```typescript
public readonly isolated: boolean;
```

- *Type:* boolean

Install each .NET SDK version in its own isolated directory.

---

##### `packageFlags`<sup>Optional</sup> <a name="packageFlags" id="mise-projen.SettingsDotnet.property.packageFlags"></a>

```typescript
public readonly packageFlags: string[];
```

- *Type:* string[]

[deprecated] Flags for every `dotnet:` tool;

the only flag, `prerelease`, includes prereleases.

---

##### `registryUrl`<sup>Optional</sup> <a name="registryUrl" id="mise-projen.SettingsDotnet.property.registryUrl"></a>

```typescript
public readonly registryUrl: string;
```

- *Type:* string

NuGet service index used to discover dotnet tool versions.

---

### SettingsErlang <a name="SettingsErlang" id="mise-projen.SettingsErlang"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsErlang.Initializer"></a>

```typescript
import { SettingsErlang } from 'mise-projen'

const settingsErlang: SettingsErlang = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsErlang.property.compile">compile</a></code> | <code>boolean</code> | Compile Erlang from source instead of using a precompiled build. |
| <code><a href="#mise-projen.SettingsErlang.property.precompiledOs">precompiledOs</a></code> | <code><a href="#mise-projen.SettingsErlangPrecompiledOs">SettingsErlangPrecompiledOs</a></code> | Ubuntu release whose precompiled Erlang build from builds.hex.pm mise installs on Linux. |

---

##### `compile`<sup>Optional</sup> <a name="compile" id="mise-projen.SettingsErlang.property.compile"></a>

```typescript
public readonly compile: boolean;
```

- *Type:* boolean

Compile Erlang from source instead of using a precompiled build.

---

##### `precompiledOs`<sup>Optional</sup> <a name="precompiledOs" id="mise-projen.SettingsErlang.property.precompiledOs"></a>

```typescript
public readonly precompiledOs: SettingsErlangPrecompiledOs;
```

- *Type:* <a href="#mise-projen.SettingsErlangPrecompiledOs">SettingsErlangPrecompiledOs</a>

Ubuntu release whose precompiled Erlang build from builds.hex.pm mise installs on Linux.

---

### SettingsForgejo <a name="SettingsForgejo" id="mise-projen.SettingsForgejo"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsForgejo.Initializer"></a>

```typescript
import { SettingsForgejo } from 'mise-projen'

const settingsForgejo: SettingsForgejo = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsForgejo.property.credentialCommand">credentialCommand</a></code> | <code>string</code> | Command that prints a Forgejo token on stdout. |
| <code><a href="#mise-projen.SettingsForgejo.property.fjCliTokens">fjCliTokens</a></code> | <code>boolean</code> | Read Forgejo tokens that the fj CLI stores in its `keys.json` file. |
| <code><a href="#mise-projen.SettingsForgejo.property.useGitCredentials">useGitCredentials</a></code> | <code>boolean</code> | Get Forgejo tokens from your Git credential helpers with `git credential fill`. |

---

##### `credentialCommand`<sup>Optional</sup> <a name="credentialCommand" id="mise-projen.SettingsForgejo.property.credentialCommand"></a>

```typescript
public readonly credentialCommand: string;
```

- *Type:* string

Command that prints a Forgejo token on stdout.

---

##### `fjCliTokens`<sup>Optional</sup> <a name="fjCliTokens" id="mise-projen.SettingsForgejo.property.fjCliTokens"></a>

```typescript
public readonly fjCliTokens: boolean;
```

- *Type:* boolean

Read Forgejo tokens that the fj CLI stores in its `keys.json` file.

---

##### `useGitCredentials`<sup>Optional</sup> <a name="useGitCredentials" id="mise-projen.SettingsForgejo.property.useGitCredentials"></a>

```typescript
public readonly useGitCredentials: boolean;
```

- *Type:* boolean

Get Forgejo tokens from your Git credential helpers with `git credential fill`.

---

### SettingsGithub <a name="SettingsGithub" id="mise-projen.SettingsGithub"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsGithub.Initializer"></a>

```typescript
import { SettingsGithub } from 'mise-projen'

const settingsGithub: SettingsGithub = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsGithub.property.credentialCommand">credentialCommand</a></code> | <code>string</code> | Command that prints a GitHub token on stdout. |
| <code><a href="#mise-projen.SettingsGithub.property.enterpriseHosts">enterpriseHosts</a></code> | <code>string[]</code> | Extra GitHub Enterprise hosts that receive your GitHub token on their `/api/v3` URLs. |
| <code><a href="#mise-projen.SettingsGithub.property.ghCliTokens">ghCliTokens</a></code> | <code>boolean</code> | Read GitHub tokens that the gh CLI stores in its `hosts.yml` file. |
| <code><a href="#mise-projen.SettingsGithub.property.githubAttestations">githubAttestations</a></code> | <code>boolean</code> | Verify GitHub artifact attestations for github backend tools. |
| <code><a href="#mise-projen.SettingsGithub.property.oauthApiUrl">oauthApiUrl</a></code> | <code>string</code> | GitHub API base URL mise uses to validate native OAuth tokens. |
| <code><a href="#mise-projen.SettingsGithub.property.oauthAuthUrl">oauthAuthUrl</a></code> | <code>string</code> | GitHub OAuth endpoint base URL for the native device flow. |
| <code><a href="#mise-projen.SettingsGithub.property.oauthCacheGet">oauthCacheGet</a></code> | <code>string</code> | Command that prints the native GitHub OAuth refresh tokens stored by github.oauth_cache_set. |
| <code><a href="#mise-projen.SettingsGithub.property.oauthCacheSecureEnclave">oauthCacheSecureEnclave</a></code> | <code>boolean</code> | Keep the native GitHub OAuth refresh token behind Touch ID in the macOS Secure Enclave. |
| <code><a href="#mise-projen.SettingsGithub.property.oauthCacheSet">oauthCacheSet</a></code> | <code>string</code> | Command that stores the native GitHub OAuth refresh tokens, read from its stdin. |
| <code><a href="#mise-projen.SettingsGithub.property.oauthClientId">oauthClientId</a></code> | <code>string</code> | GitHub App client ID that turns on native OAuth device-flow tokens. |
| <code><a href="#mise-projen.SettingsGithub.property.oauthCopyCode">oauthCopyCode</a></code> | <code>boolean</code> | Copy the one-time device code to the clipboard during the native GitHub OAuth device flow. |
| <code><a href="#mise-projen.SettingsGithub.property.oauthExportEnv">oauthExportEnv</a></code> | <code>string</code> | Environment variable that mise exports the native GitHub OAuth token under; |
| <code><a href="#mise-projen.SettingsGithub.property.oauthOpenBrowser">oauthOpenBrowser</a></code> | <code>boolean</code> | Open the verification page in your browser during the native GitHub OAuth device flow. |
| <code><a href="#mise-projen.SettingsGithub.property.oauthScopes">oauthScopes</a></code> | <code>string</code> | OAuth scopes requested for native GitHub device-flow tokens. |
| <code><a href="#mise-projen.SettingsGithub.property.slsa">slsa</a></code> | <code>boolean</code> | Verify SLSA provenance for github backend tools that name a signer. |
| <code><a href="#mise-projen.SettingsGithub.property.useGitCredentials">useGitCredentials</a></code> | <code>boolean</code> | Get GitHub tokens from your Git credential helpers with `git credential fill`. |

---

##### `credentialCommand`<sup>Optional</sup> <a name="credentialCommand" id="mise-projen.SettingsGithub.property.credentialCommand"></a>

```typescript
public readonly credentialCommand: string;
```

- *Type:* string

Command that prints a GitHub token on stdout.

---

##### `enterpriseHosts`<sup>Optional</sup> <a name="enterpriseHosts" id="mise-projen.SettingsGithub.property.enterpriseHosts"></a>

```typescript
public readonly enterpriseHosts: string[];
```

- *Type:* string[]

Extra GitHub Enterprise hosts that receive your GitHub token on their `/api/v3` URLs.

---

##### `ghCliTokens`<sup>Optional</sup> <a name="ghCliTokens" id="mise-projen.SettingsGithub.property.ghCliTokens"></a>

```typescript
public readonly ghCliTokens: boolean;
```

- *Type:* boolean

Read GitHub tokens that the gh CLI stores in its `hosts.yml` file.

---

##### `githubAttestations`<sup>Optional</sup> <a name="githubAttestations" id="mise-projen.SettingsGithub.property.githubAttestations"></a>

```typescript
public readonly githubAttestations: boolean;
```

- *Type:* boolean

Verify GitHub artifact attestations for github backend tools.

---

##### `oauthApiUrl`<sup>Optional</sup> <a name="oauthApiUrl" id="mise-projen.SettingsGithub.property.oauthApiUrl"></a>

```typescript
public readonly oauthApiUrl: string;
```

- *Type:* string

GitHub API base URL mise uses to validate native OAuth tokens.

---

##### `oauthAuthUrl`<sup>Optional</sup> <a name="oauthAuthUrl" id="mise-projen.SettingsGithub.property.oauthAuthUrl"></a>

```typescript
public readonly oauthAuthUrl: string;
```

- *Type:* string

GitHub OAuth endpoint base URL for the native device flow.

---

##### `oauthCacheGet`<sup>Optional</sup> <a name="oauthCacheGet" id="mise-projen.SettingsGithub.property.oauthCacheGet"></a>

```typescript
public readonly oauthCacheGet: string;
```

- *Type:* string

Command that prints the native GitHub OAuth refresh tokens stored by github.oauth_cache_set.

---

##### `oauthCacheSecureEnclave`<sup>Optional</sup> <a name="oauthCacheSecureEnclave" id="mise-projen.SettingsGithub.property.oauthCacheSecureEnclave"></a>

```typescript
public readonly oauthCacheSecureEnclave: boolean;
```

- *Type:* boolean

Keep the native GitHub OAuth refresh token behind Touch ID in the macOS Secure Enclave.

---

##### `oauthCacheSet`<sup>Optional</sup> <a name="oauthCacheSet" id="mise-projen.SettingsGithub.property.oauthCacheSet"></a>

```typescript
public readonly oauthCacheSet: string;
```

- *Type:* string

Command that stores the native GitHub OAuth refresh tokens, read from its stdin.

---

##### `oauthClientId`<sup>Optional</sup> <a name="oauthClientId" id="mise-projen.SettingsGithub.property.oauthClientId"></a>

```typescript
public readonly oauthClientId: string;
```

- *Type:* string

GitHub App client ID that turns on native OAuth device-flow tokens.

---

##### `oauthCopyCode`<sup>Optional</sup> <a name="oauthCopyCode" id="mise-projen.SettingsGithub.property.oauthCopyCode"></a>

```typescript
public readonly oauthCopyCode: boolean;
```

- *Type:* boolean

Copy the one-time device code to the clipboard during the native GitHub OAuth device flow.

---

##### `oauthExportEnv`<sup>Optional</sup> <a name="oauthExportEnv" id="mise-projen.SettingsGithub.property.oauthExportEnv"></a>

```typescript
public readonly oauthExportEnv: string;
```

- *Type:* string

Environment variable that mise exports the native GitHub OAuth token under;

empty turns the export off.

---

##### `oauthOpenBrowser`<sup>Optional</sup> <a name="oauthOpenBrowser" id="mise-projen.SettingsGithub.property.oauthOpenBrowser"></a>

```typescript
public readonly oauthOpenBrowser: boolean;
```

- *Type:* boolean

Open the verification page in your browser during the native GitHub OAuth device flow.

---

##### `oauthScopes`<sup>Optional</sup> <a name="oauthScopes" id="mise-projen.SettingsGithub.property.oauthScopes"></a>

```typescript
public readonly oauthScopes: string;
```

- *Type:* string

OAuth scopes requested for native GitHub device-flow tokens.

---

##### `slsa`<sup>Optional</sup> <a name="slsa" id="mise-projen.SettingsGithub.property.slsa"></a>

```typescript
public readonly slsa: boolean;
```

- *Type:* boolean

Verify SLSA provenance for github backend tools that name a signer.

---

##### `useGitCredentials`<sup>Optional</sup> <a name="useGitCredentials" id="mise-projen.SettingsGithub.property.useGitCredentials"></a>

```typescript
public readonly useGitCredentials: boolean;
```

- *Type:* boolean

Get GitHub tokens from your Git credential helpers with `git credential fill`.

---

### SettingsGithubRelay <a name="SettingsGithubRelay" id="mise-projen.SettingsGithubRelay"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsGithubRelay.Initializer"></a>

```typescript
import { SettingsGithubRelay } from 'mise-projen'

const settingsGithubRelay: SettingsGithubRelay = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsGithubRelay.property.concurrency">concurrency</a></code> | <code>number</code> | Maximum relayed GitHub requests that run at once, from 1 to 32; |
| <code><a href="#mise-projen.SettingsGithubRelay.property.logFormat">logFormat</a></code> | <code><a href="#mise-projen.SettingsGithubRelayLogFormat">SettingsGithubRelayLogFormat</a></code> | Format of GitHub relay request logs and the end-of-session summary. |
| <code><a href="#mise-projen.SettingsGithubRelay.property.logRequests">logRequests</a></code> | <code>boolean</code> | Log each relayed GitHub request, without credentials, on this machine's stderr. |
| <code><a href="#mise-projen.SettingsGithubRelay.property.maxDuration">maxDuration</a></code> | <code>string</code> | How long a GitHub relay lends access; |
| <code><a href="#mise-projen.SettingsGithubRelay.property.requestTimeout">requestTimeout</a></code> | <code>string</code> | Time limit for one relayed GitHub request, including streaming its response. |

---

##### `concurrency`<sup>Optional</sup> <a name="concurrency" id="mise-projen.SettingsGithubRelay.property.concurrency"></a>

```typescript
public readonly concurrency: number;
```

- *Type:* number

Maximum relayed GitHub requests that run at once, from 1 to 32;

more requests fail instead of waiting.

---

##### `logFormat`<sup>Optional</sup> <a name="logFormat" id="mise-projen.SettingsGithubRelay.property.logFormat"></a>

```typescript
public readonly logFormat: SettingsGithubRelayLogFormat;
```

- *Type:* <a href="#mise-projen.SettingsGithubRelayLogFormat">SettingsGithubRelayLogFormat</a>

Format of GitHub relay request logs and the end-of-session summary.

---

##### `logRequests`<sup>Optional</sup> <a name="logRequests" id="mise-projen.SettingsGithubRelay.property.logRequests"></a>

```typescript
public readonly logRequests: boolean;
```

- *Type:* boolean

Log each relayed GitHub request, without credentials, on this machine's stderr.

---

##### `maxDuration`<sup>Optional</sup> <a name="maxDuration" id="mise-projen.SettingsGithubRelay.property.maxDuration"></a>

```typescript
public readonly maxDuration: string;
```

- *Type:* string

How long a GitHub relay lends access;

`0s` lasts until the session ends.

---

##### `requestTimeout`<sup>Optional</sup> <a name="requestTimeout" id="mise-projen.SettingsGithubRelay.property.requestTimeout"></a>

```typescript
public readonly requestTimeout: string;
```

- *Type:* string

Time limit for one relayed GitHub request, including streaming its response.

---

### SettingsGitlab <a name="SettingsGitlab" id="mise-projen.SettingsGitlab"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsGitlab.Initializer"></a>

```typescript
import { SettingsGitlab } from 'mise-projen'

const settingsGitlab: SettingsGitlab = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsGitlab.property.credentialCommand">credentialCommand</a></code> | <code>string</code> | Command that prints a GitLab token on stdout. |
| <code><a href="#mise-projen.SettingsGitlab.property.glabCliTokens">glabCliTokens</a></code> | <code>boolean</code> | Read GitLab tokens that the glab CLI stores in its `config.yml` file. |
| <code><a href="#mise-projen.SettingsGitlab.property.useGitCredentials">useGitCredentials</a></code> | <code>boolean</code> | Get GitLab tokens from your Git credential helpers with `git credential fill`. |

---

##### `credentialCommand`<sup>Optional</sup> <a name="credentialCommand" id="mise-projen.SettingsGitlab.property.credentialCommand"></a>

```typescript
public readonly credentialCommand: string;
```

- *Type:* string

Command that prints a GitLab token on stdout.

---

##### `glabCliTokens`<sup>Optional</sup> <a name="glabCliTokens" id="mise-projen.SettingsGitlab.property.glabCliTokens"></a>

```typescript
public readonly glabCliTokens: boolean;
```

- *Type:* boolean

Read GitLab tokens that the glab CLI stores in its `config.yml` file.

---

##### `useGitCredentials`<sup>Optional</sup> <a name="useGitCredentials" id="mise-projen.SettingsGitlab.property.useGitCredentials"></a>

```typescript
public readonly useGitCredentials: boolean;
```

- *Type:* boolean

Get GitLab tokens from your Git credential helpers with `git credential fill`.

---

### SettingsGo <a name="SettingsGo" id="mise-projen.SettingsGo"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsGo.Initializer"></a>

```typescript
import { SettingsGo } from 'mise-projen'

const settingsGo: SettingsGo = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsGo.property.defaultPackagesFile">defaultPackagesFile</a></code> | <code>string</code> | [deprecated] File listing Go packages to install with every Go version. |
| <code><a href="#mise-projen.SettingsGo.property.downloadMirror">downloadMirror</a></code> | <code>string</code> | Base URL that mise downloads Go archives and their checksums from. |
| <code><a href="#mise-projen.SettingsGo.property.repo">repo</a></code> | <code>string</code> | Git repository mise lists Go versions from. |
| <code><a href="#mise-projen.SettingsGo.property.setGobin">setGobin</a></code> | <code>boolean</code> | Set `GOBIN` so `go install` puts binaries in the active Go version's directory. |
| <code><a href="#mise-projen.SettingsGo.property.setGopath">setGopath</a></code> | <code>boolean</code> | [deprecated] Set `GOPATH` to the `packages` directory inside the active Go install. |
| <code><a href="#mise-projen.SettingsGo.property.setGoroot">setGoroot</a></code> | <code>boolean</code> | Set `GOROOT` to the active Go version's install directory. |
| <code><a href="#mise-projen.SettingsGo.property.skipChecksum">skipChecksum</a></code> | <code>boolean</code> | Skip SHA-256 verification of Go downloads. |

---

##### `defaultPackagesFile`<sup>Optional</sup> <a name="defaultPackagesFile" id="mise-projen.SettingsGo.property.defaultPackagesFile"></a>

```typescript
public readonly defaultPackagesFile: string;
```

- *Type:* string

[deprecated] File listing Go packages to install with every Go version.

---

##### `downloadMirror`<sup>Optional</sup> <a name="downloadMirror" id="mise-projen.SettingsGo.property.downloadMirror"></a>

```typescript
public readonly downloadMirror: string;
```

- *Type:* string

Base URL that mise downloads Go archives and their checksums from.

---

##### `repo`<sup>Optional</sup> <a name="repo" id="mise-projen.SettingsGo.property.repo"></a>

```typescript
public readonly repo: string;
```

- *Type:* string

Git repository mise lists Go versions from.

---

##### `setGobin`<sup>Optional</sup> <a name="setGobin" id="mise-projen.SettingsGo.property.setGobin"></a>

```typescript
public readonly setGobin: boolean;
```

- *Type:* boolean

Set `GOBIN` so `go install` puts binaries in the active Go version's directory.

---

##### `setGopath`<sup>Optional</sup> <a name="setGopath" id="mise-projen.SettingsGo.property.setGopath"></a>

```typescript
public readonly setGopath: boolean;
```

- *Type:* boolean

[deprecated] Set `GOPATH` to the `packages` directory inside the active Go install.

---

##### `setGoroot`<sup>Optional</sup> <a name="setGoroot" id="mise-projen.SettingsGo.property.setGoroot"></a>

```typescript
public readonly setGoroot: boolean;
```

- *Type:* boolean

Set `GOROOT` to the active Go version's install directory.

---

##### `skipChecksum`<sup>Optional</sup> <a name="skipChecksum" id="mise-projen.SettingsGo.property.skipChecksum"></a>

```typescript
public readonly skipChecksum: boolean;
```

- *Type:* boolean

Skip SHA-256 verification of Go downloads.

---

### SettingsHistory <a name="SettingsHistory" id="mise-projen.SettingsHistory"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsHistory.Initializer"></a>

```typescript
import { SettingsHistory } from 'mise-projen'

const settingsHistory: SettingsHistory = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsHistory.property.allowPlaintextHistory">allowPlaintextHistory</a></code> | <code>boolean</code> | Allow publishing or applying history that holds plaintext copies of files now marked for encryption, or publishing versions that look like they contain secrets. |
| <code><a href="#mise-projen.SettingsHistory.property.allowSecretPaths">allowSecretPaths</a></code> | <code>string[]</code> | Path globs skipped by the secret scan of saved versions. |
| <code><a href="#mise-projen.SettingsHistory.property.allowSecretValues">allowSecretValues</a></code> | <code>string[]</code> | Values the secret scan of saved versions accepts, such as a known placeholder. |
| <code><a href="#mise-projen.SettingsHistory.property.describeCommand">describeCommand</a></code> | <code>string</code> | Command, such as an AI agent, that writes the description of each checkpoint the history watcher saves. |
| <code><a href="#mise-projen.SettingsHistory.property.enabled">enabled</a></code> | <code>boolean</code> | Record Git checkpoints of tracked files around bootstrap operations and on explicit saves. |
| <code><a href="#mise-projen.SettingsHistory.property.fetchInterval">fetchInterval</a></code> | <code>string</code> | How often the history watcher fetches from the setup repository. |
| <code><a href="#mise-projen.SettingsHistory.property.lockWait">lockWait</a></code> | <code>string</code> | How long a command waits for another history operation before failing. |
| <code><a href="#mise-projen.SettingsHistory.property.notify">notify</a></code> | <code>boolean</code> | Show a desktop notification when a sync conflict pauses sharing. |
| <code><a href="#mise-projen.SettingsHistory.property.sync">sync</a></code> | <code><a href="#mise-projen.SettingsHistorySync">SettingsHistorySync</a></code> | What the history watcher shares with a connected setup repository on its own. |
| <code><a href="#mise-projen.SettingsHistory.property.syncInterval">syncInterval</a></code> | <code>string</code> | Minimum time between automatic publishes to the setup repository after a save. |
| <code><a href="#mise-projen.SettingsHistory.property.watch">watch</a></code> | <code><a href="#mise-projen.SettingsHistoryWatch">SettingsHistoryWatch</a></code> | *No description.* |

---

##### `allowPlaintextHistory`<sup>Optional</sup> <a name="allowPlaintextHistory" id="mise-projen.SettingsHistory.property.allowPlaintextHistory"></a>

```typescript
public readonly allowPlaintextHistory: boolean;
```

- *Type:* boolean

Allow publishing or applying history that holds plaintext copies of files now marked for encryption, or publishing versions that look like they contain secrets.

---

##### `allowSecretPaths`<sup>Optional</sup> <a name="allowSecretPaths" id="mise-projen.SettingsHistory.property.allowSecretPaths"></a>

```typescript
public readonly allowSecretPaths: string[];
```

- *Type:* string[]

Path globs skipped by the secret scan of saved versions.

---

##### `allowSecretValues`<sup>Optional</sup> <a name="allowSecretValues" id="mise-projen.SettingsHistory.property.allowSecretValues"></a>

```typescript
public readonly allowSecretValues: string[];
```

- *Type:* string[]

Values the secret scan of saved versions accepts, such as a known placeholder.

---

##### `describeCommand`<sup>Optional</sup> <a name="describeCommand" id="mise-projen.SettingsHistory.property.describeCommand"></a>

```typescript
public readonly describeCommand: string;
```

- *Type:* string

Command, such as an AI agent, that writes the description of each checkpoint the history watcher saves.

---

##### `enabled`<sup>Optional</sup> <a name="enabled" id="mise-projen.SettingsHistory.property.enabled"></a>

```typescript
public readonly enabled: boolean;
```

- *Type:* boolean

Record Git checkpoints of tracked files around bootstrap operations and on explicit saves.

---

##### `fetchInterval`<sup>Optional</sup> <a name="fetchInterval" id="mise-projen.SettingsHistory.property.fetchInterval"></a>

```typescript
public readonly fetchInterval: string;
```

- *Type:* string

How often the history watcher fetches from the setup repository.

---

##### `lockWait`<sup>Optional</sup> <a name="lockWait" id="mise-projen.SettingsHistory.property.lockWait"></a>

```typescript
public readonly lockWait: string;
```

- *Type:* string

How long a command waits for another history operation before failing.

---

##### `notify`<sup>Optional</sup> <a name="notify" id="mise-projen.SettingsHistory.property.notify"></a>

```typescript
public readonly notify: boolean;
```

- *Type:* boolean

Show a desktop notification when a sync conflict pauses sharing.

---

##### `sync`<sup>Optional</sup> <a name="sync" id="mise-projen.SettingsHistory.property.sync"></a>

```typescript
public readonly sync: SettingsHistorySync;
```

- *Type:* <a href="#mise-projen.SettingsHistorySync">SettingsHistorySync</a>

What the history watcher shares with a connected setup repository on its own.

---

##### `syncInterval`<sup>Optional</sup> <a name="syncInterval" id="mise-projen.SettingsHistory.property.syncInterval"></a>

```typescript
public readonly syncInterval: string;
```

- *Type:* string

Minimum time between automatic publishes to the setup repository after a save.

---

##### `watch`<sup>Optional</sup> <a name="watch" id="mise-projen.SettingsHistory.property.watch"></a>

```typescript
public readonly watch: SettingsHistoryWatch;
```

- *Type:* <a href="#mise-projen.SettingsHistoryWatch">SettingsHistoryWatch</a>

---

### SettingsHistoryWatch <a name="SettingsHistoryWatch" id="mise-projen.SettingsHistoryWatch"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsHistoryWatch.Initializer"></a>

```typescript
import { SettingsHistoryWatch } from 'mise-projen'

const settingsHistoryWatch: SettingsHistoryWatch = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsHistoryWatch.property.debounce">debounce</a></code> | <code>string</code> | How long a changed file must stay unchanged before the history watcher saves it. |
| <code><a href="#mise-projen.SettingsHistoryWatch.property.maxInterval">maxInterval</a></code> | <code>string</code> | Longest save interval the history watcher uses for a file that changes constantly. |
| <code><a href="#mise-projen.SettingsHistoryWatch.property.reconcile">reconcile</a></code> | <code>string</code> | How often the history watcher rescans all tracked files for changes it missed. |

---

##### `debounce`<sup>Optional</sup> <a name="debounce" id="mise-projen.SettingsHistoryWatch.property.debounce"></a>

```typescript
public readonly debounce: string;
```

- *Type:* string

How long a changed file must stay unchanged before the history watcher saves it.

---

##### `maxInterval`<sup>Optional</sup> <a name="maxInterval" id="mise-projen.SettingsHistoryWatch.property.maxInterval"></a>

```typescript
public readonly maxInterval: string;
```

- *Type:* string

Longest save interval the history watcher uses for a file that changes constantly.

---

##### `reconcile`<sup>Optional</sup> <a name="reconcile" id="mise-projen.SettingsHistoryWatch.property.reconcile"></a>

```typescript
public readonly reconcile: string;
```

- *Type:* string

How often the history watcher rescans all tracked files for changes it missed.

---

### SettingsHookEnv <a name="SettingsHookEnv" id="mise-projen.SettingsHookEnv"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsHookEnv.Initializer"></a>

```typescript
import { SettingsHookEnv } from 'mise-projen'

const settingsHookEnv: SettingsHookEnv = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsHookEnv.property.cacheTtl">cacheTtl</a></code> | <code>string</code> | How long the shell hook reuses its last config file check, for slow filesystems such as NFS. |
| <code><a href="#mise-projen.SettingsHookEnv.property.chpwdOnly">chpwdOnly</a></code> | <code>boolean</code> | Run the shell hook's full config check only when you change directories, not at every prompt. |

---

##### `cacheTtl`<sup>Optional</sup> <a name="cacheTtl" id="mise-projen.SettingsHookEnv.property.cacheTtl"></a>

```typescript
public readonly cacheTtl: string;
```

- *Type:* string

How long the shell hook reuses its last config file check, for slow filesystems such as NFS.

---

##### `chpwdOnly`<sup>Optional</sup> <a name="chpwdOnly" id="mise-projen.SettingsHookEnv.property.chpwdOnly"></a>

```typescript
public readonly chpwdOnly: boolean;
```

- *Type:* boolean

Run the shell hook's full config check only when you change directories, not at every prompt.

---

### SettingsHttp <a name="SettingsHttp" id="mise-projen.SettingsHttp"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsHttp.Initializer"></a>

```typescript
import { SettingsHttp } from 'mise-projen'

const settingsHttp: SettingsHttp = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsHttp.property.credentials">credentials</a></code> | <code>{[ key: string ]: <a href="#mise-projen.SettingsHttpCredentials">SettingsHttpCredentials</a>}</code> | Credentials mise sends to specific hosts, from a command or a Git credential helper run at request time. |

---

##### `credentials`<sup>Optional</sup> <a name="credentials" id="mise-projen.SettingsHttp.property.credentials"></a>

```typescript
public readonly credentials: {[ key: string ]: SettingsHttpCredentials};
```

- *Type:* {[ key: string ]: <a href="#mise-projen.SettingsHttpCredentials">SettingsHttpCredentials</a>}

Credentials mise sends to specific hosts, from a command or a Git credential helper run at request time.

---

### SettingsHttpCredentials <a name="SettingsHttpCredentials" id="mise-projen.SettingsHttpCredentials"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsHttpCredentials.Initializer"></a>

```typescript
import { SettingsHttpCredentials } from 'mise-projen'

const settingsHttpCredentials: SettingsHttpCredentials = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsHttpCredentials.property.command">command</a></code> | <code>string</code> | Shell command that prints the secret on stdout. |
| <code><a href="#mise-projen.SettingsHttpCredentials.property.gitCredentials">gitCredentials</a></code> | <code>boolean</code> | Ask `git credential fill` for the host. |
| <code><a href="#mise-projen.SettingsHttpCredentials.property.scheme">scheme</a></code> | <code><a href="#mise-projen.SettingsHttpCredentialsScheme">SettingsHttpCredentialsScheme</a></code> | How to send the secret: `Authorization: Bearer` or HTTP Basic. |
| <code><a href="#mise-projen.SettingsHttpCredentials.property.username">username</a></code> | <code>string</code> | With `scheme = "basic"`, the user name; |

---

##### `command`<sup>Optional</sup> <a name="command" id="mise-projen.SettingsHttpCredentials.property.command"></a>

```typescript
public readonly command: string;
```

- *Type:* string

Shell command that prints the secret on stdout.

---

##### `gitCredentials`<sup>Optional</sup> <a name="gitCredentials" id="mise-projen.SettingsHttpCredentials.property.gitCredentials"></a>

```typescript
public readonly gitCredentials: boolean;
```

- *Type:* boolean

Ask `git credential fill` for the host.

---

##### `scheme`<sup>Optional</sup> <a name="scheme" id="mise-projen.SettingsHttpCredentials.property.scheme"></a>

```typescript
public readonly scheme: SettingsHttpCredentialsScheme;
```

- *Type:* <a href="#mise-projen.SettingsHttpCredentialsScheme">SettingsHttpCredentialsScheme</a>

How to send the secret: `Authorization: Bearer` or HTTP Basic.

---

##### `username`<sup>Optional</sup> <a name="username" id="mise-projen.SettingsHttpCredentials.property.username"></a>

```typescript
public readonly username: string;
```

- *Type:* string

With `scheme = "basic"`, the user name;

`command` then prints only the password.

---

### SettingsJava <a name="SettingsJava" id="mise-projen.SettingsJava"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsJava.Initializer"></a>

```typescript
import { SettingsJava } from 'mise-projen'

const settingsJava: SettingsJava = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsJava.property.shorthandVendor">shorthandVendor</a></code> | <code>string</code> | Vendor used for a Java version without a vendor prefix, such as `java@21`. |

---

##### `shorthandVendor`<sup>Optional</sup> <a name="shorthandVendor" id="mise-projen.SettingsJava.property.shorthandVendor"></a>

```typescript
public readonly shorthandVendor: string;
```

- *Type:* string

Vendor used for a Java version without a vendor prefix, such as `java@21`.

---

### SettingsNix <a name="SettingsNix" id="mise-projen.SettingsNix"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsNix.Initializer"></a>

```typescript
import { SettingsNix } from 'mise-projen'

const settingsNix: SettingsNix = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsNix.property.localBuilds">localBuilds</a></code> | <code>boolean</code> | Build Nix flake outputs and dev shell inputs that the signed cache lacks. |
| <code><a href="#mise-projen.SettingsNix.property.prefer">prefer</a></code> | <code>boolean</code> | Prefer the experimental Nix backend for registry tools that offer it on this platform. |
| <code><a href="#mise-projen.SettingsNix.property.systemStore">systemStore</a></code> | <code>boolean</code> | Use a /nix/store set up for you with `mise nix store setup` for `mise nix dev` and, on Linux, `mise nix run --sandbox`, with no relocation. |

---

##### `localBuilds`<sup>Optional</sup> <a name="localBuilds" id="mise-projen.SettingsNix.property.localBuilds"></a>

```typescript
public readonly localBuilds: boolean;
```

- *Type:* boolean

Build Nix flake outputs and dev shell inputs that the signed cache lacks.

---

##### `prefer`<sup>Optional</sup> <a name="prefer" id="mise-projen.SettingsNix.property.prefer"></a>

```typescript
public readonly prefer: boolean;
```

- *Type:* boolean

Prefer the experimental Nix backend for registry tools that offer it on this platform.

---

##### `systemStore`<sup>Optional</sup> <a name="systemStore" id="mise-projen.SettingsNix.property.systemStore"></a>

```typescript
public readonly systemStore: boolean;
```

- *Type:* boolean

Use a /nix/store set up for you with `mise nix store setup` for `mise nix dev` and, on Linux, `mise nix run --sandbox`, with no relocation.

---

### SettingsNode <a name="SettingsNode" id="mise-projen.SettingsNode"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsNode.Initializer"></a>

```typescript
import { SettingsNode } from 'mise-projen'

const settingsNode: SettingsNode = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsNode.property.applyPatches">applyPatches</a></code> | <code>string</code> | Patch files or URLs to apply to the Node.js source before building it. |
| <code><a href="#mise-projen.SettingsNode.property.cflags">cflags</a></code> | <code>string</code> | Extra `CFLAGS` for compiling Node.js, for example to replace `-O3`. |
| <code><a href="#mise-projen.SettingsNode.property.compile">compile</a></code> | <code>boolean</code> | Compile Node.js from source instead of using a precompiled build. |
| <code><a href="#mise-projen.SettingsNode.property.concurrency">concurrency</a></code> | <code>number</code> | Number of parallel jobs (`make -j`) when compiling Node.js. |
| <code><a href="#mise-projen.SettingsNode.property.configureOpts">configureOpts</a></code> | <code>string</code> | Extra arguments for `./configure` when compiling Node.js. |
| <code><a href="#mise-projen.SettingsNode.property.corepack">corepack</a></code> | <code>boolean</code> | Run `corepack enable` after installing a Node.js version, so `yarn` and `pnpm` go through Corepack. |
| <code><a href="#mise-projen.SettingsNode.property.defaultPackagesFile">defaultPackagesFile</a></code> | <code>string</code> | [deprecated] File listing npm packages to install globally into each new Node.js version. |
| <code><a href="#mise-projen.SettingsNode.property.flavor">flavor</a></code> | <code>string</code> | Linux build flavor of Node.js to download, such as `musl` or `glibc-217`. |
| <code><a href="#mise-projen.SettingsNode.property.gpgVerify">gpgVerify</a></code> | <code>boolean</code> | Check the OpenPGP signature of the `SHASUMS256.txt` file that `node.verify` checks downloads against. |
| <code><a href="#mise-projen.SettingsNode.property.make">make</a></code> | <code>string</code> | Command to run instead of `make` when compiling Node.js, such as `gmake`. |
| <code><a href="#mise-projen.SettingsNode.property.makeInstallOpts">makeInstallOpts</a></code> | <code>string</code> | Extra arguments for `make install` when compiling Node.js. |
| <code><a href="#mise-projen.SettingsNode.property.makeOpts">makeOpts</a></code> | <code>string</code> | Extra arguments for `make` when compiling Node.js. |
| <code><a href="#mise-projen.SettingsNode.property.mirrorUrl">mirrorUrl</a></code> | <code>string</code> | Base URL that mise downloads Node.js archives and their `SHASUMS256.txt` checksums from. |
| <code><a href="#mise-projen.SettingsNode.property.ninja">ninja</a></code> | <code>boolean</code> | Build Node.js with ninja instead of make when compiling from source. |
| <code><a href="#mise-projen.SettingsNode.property.nodenvRoot">nodenvRoot</a></code> | <code>string</code> | Root directory of nodenv, which `mise sync node --nodenv` imports Node.js versions from. |
| <code><a href="#mise-projen.SettingsNode.property.npmShim">npmShim</a></code> | <code>boolean</code> | Wrap each Node.js version's `npm` so that `npm install -g` runs `mise reshim` afterwards. |
| <code><a href="#mise-projen.SettingsNode.property.nvmDir">nvmDir</a></code> | <code>string</code> | Directory of nvm, which `mise sync node --nvm` imports Node.js versions from. |
| <code><a href="#mise-projen.SettingsNode.property.verify">verify</a></code> | <code>boolean</code> | Verify downloaded Node.js archives against the SHA-256 checksums in `SHASUMS256.txt`. |

---

##### `applyPatches`<sup>Optional</sup> <a name="applyPatches" id="mise-projen.SettingsNode.property.applyPatches"></a>

```typescript
public readonly applyPatches: string;
```

- *Type:* string

Patch files or URLs to apply to the Node.js source before building it.

---

##### `cflags`<sup>Optional</sup> <a name="cflags" id="mise-projen.SettingsNode.property.cflags"></a>

```typescript
public readonly cflags: string;
```

- *Type:* string

Extra `CFLAGS` for compiling Node.js, for example to replace `-O3`.

---

##### `compile`<sup>Optional</sup> <a name="compile" id="mise-projen.SettingsNode.property.compile"></a>

```typescript
public readonly compile: boolean;
```

- *Type:* boolean

Compile Node.js from source instead of using a precompiled build.

---

##### `concurrency`<sup>Optional</sup> <a name="concurrency" id="mise-projen.SettingsNode.property.concurrency"></a>

```typescript
public readonly concurrency: number;
```

- *Type:* number

Number of parallel jobs (`make -j`) when compiling Node.js.

---

##### `configureOpts`<sup>Optional</sup> <a name="configureOpts" id="mise-projen.SettingsNode.property.configureOpts"></a>

```typescript
public readonly configureOpts: string;
```

- *Type:* string

Extra arguments for `./configure` when compiling Node.js.

---

##### `corepack`<sup>Optional</sup> <a name="corepack" id="mise-projen.SettingsNode.property.corepack"></a>

```typescript
public readonly corepack: boolean;
```

- *Type:* boolean

Run `corepack enable` after installing a Node.js version, so `yarn` and `pnpm` go through Corepack.

---

##### `defaultPackagesFile`<sup>Optional</sup> <a name="defaultPackagesFile" id="mise-projen.SettingsNode.property.defaultPackagesFile"></a>

```typescript
public readonly defaultPackagesFile: string;
```

- *Type:* string

[deprecated] File listing npm packages to install globally into each new Node.js version.

---

##### `flavor`<sup>Optional</sup> <a name="flavor" id="mise-projen.SettingsNode.property.flavor"></a>

```typescript
public readonly flavor: string;
```

- *Type:* string

Linux build flavor of Node.js to download, such as `musl` or `glibc-217`.

---

##### `gpgVerify`<sup>Optional</sup> <a name="gpgVerify" id="mise-projen.SettingsNode.property.gpgVerify"></a>

```typescript
public readonly gpgVerify: boolean;
```

- *Type:* boolean

Check the OpenPGP signature of the `SHASUMS256.txt` file that `node.verify` checks downloads against.

---

##### `make`<sup>Optional</sup> <a name="make" id="mise-projen.SettingsNode.property.make"></a>

```typescript
public readonly make: string;
```

- *Type:* string

Command to run instead of `make` when compiling Node.js, such as `gmake`.

---

##### `makeInstallOpts`<sup>Optional</sup> <a name="makeInstallOpts" id="mise-projen.SettingsNode.property.makeInstallOpts"></a>

```typescript
public readonly makeInstallOpts: string;
```

- *Type:* string

Extra arguments for `make install` when compiling Node.js.

---

##### `makeOpts`<sup>Optional</sup> <a name="makeOpts" id="mise-projen.SettingsNode.property.makeOpts"></a>

```typescript
public readonly makeOpts: string;
```

- *Type:* string

Extra arguments for `make` when compiling Node.js.

---

##### `mirrorUrl`<sup>Optional</sup> <a name="mirrorUrl" id="mise-projen.SettingsNode.property.mirrorUrl"></a>

```typescript
public readonly mirrorUrl: string;
```

- *Type:* string

Base URL that mise downloads Node.js archives and their `SHASUMS256.txt` checksums from.

---

##### `ninja`<sup>Optional</sup> <a name="ninja" id="mise-projen.SettingsNode.property.ninja"></a>

```typescript
public readonly ninja: boolean;
```

- *Type:* boolean

Build Node.js with ninja instead of make when compiling from source.

---

##### `nodenvRoot`<sup>Optional</sup> <a name="nodenvRoot" id="mise-projen.SettingsNode.property.nodenvRoot"></a>

```typescript
public readonly nodenvRoot: string;
```

- *Type:* string

Root directory of nodenv, which `mise sync node --nodenv` imports Node.js versions from.

---

##### `npmShim`<sup>Optional</sup> <a name="npmShim" id="mise-projen.SettingsNode.property.npmShim"></a>

```typescript
public readonly npmShim: boolean;
```

- *Type:* boolean

Wrap each Node.js version's `npm` so that `npm install -g` runs `mise reshim` afterwards.

---

##### `nvmDir`<sup>Optional</sup> <a name="nvmDir" id="mise-projen.SettingsNode.property.nvmDir"></a>

```typescript
public readonly nvmDir: string;
```

- *Type:* string

Directory of nvm, which `mise sync node --nvm` imports Node.js versions from.

---

##### `verify`<sup>Optional</sup> <a name="verify" id="mise-projen.SettingsNode.property.verify"></a>

```typescript
public readonly verify: boolean;
```

- *Type:* boolean

Verify downloaded Node.js archives against the SHA-256 checksums in `SHASUMS256.txt`.

---

### SettingsNpm <a name="SettingsNpm" id="mise-projen.SettingsNpm"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsNpm.Initializer"></a>

```typescript
import { SettingsNpm } from 'mise-projen'

const settingsNpm: SettingsNpm = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsNpm.property.bun">bun</a></code> | <code>boolean</code> | [deprecated] Install `npm:` tools with bun; |
| <code><a href="#mise-projen.SettingsNpm.property.packageManager">packageManager</a></code> | <code><a href="#mise-projen.SettingsNpmPackageManager">SettingsNpmPackageManager</a></code> | Package manager that installs `npm:` tools. |
| <code><a href="#mise-projen.SettingsNpm.property.provenance">provenance</a></code> | <code>boolean</code> | Verify the Sigstore provenance npm publishes for an `npm:` tool's own package. |
| <code><a href="#mise-projen.SettingsNpm.property.provenanceMirrors">provenanceMirrors</a></code> | <code>string[]</code> | npm registries that mirror registry.npmjs.org, attestations included, so mise verifies provenance through them. |
| <code><a href="#mise-projen.SettingsNpm.property.shellOut">shellOut</a></code> | <code>boolean</code> | Use the npm CLI instead of mise's built-in client for `npm:` version metadata and default installs. |

---

##### `bun`<sup>Optional</sup> <a name="bun" id="mise-projen.SettingsNpm.property.bun"></a>

```typescript
public readonly bun: boolean;
```

- *Type:* boolean

[deprecated] Install `npm:` tools with bun;

same as `npm.package_manager = "bun"`.

---

##### `packageManager`<sup>Optional</sup> <a name="packageManager" id="mise-projen.SettingsNpm.property.packageManager"></a>

```typescript
public readonly packageManager: SettingsNpmPackageManager;
```

- *Type:* <a href="#mise-projen.SettingsNpmPackageManager">SettingsNpmPackageManager</a>

Package manager that installs `npm:` tools.

---

##### `provenance`<sup>Optional</sup> <a name="provenance" id="mise-projen.SettingsNpm.property.provenance"></a>

```typescript
public readonly provenance: boolean;
```

- *Type:* boolean

Verify the Sigstore provenance npm publishes for an `npm:` tool's own package.

---

##### `provenanceMirrors`<sup>Optional</sup> <a name="provenanceMirrors" id="mise-projen.SettingsNpm.property.provenanceMirrors"></a>

```typescript
public readonly provenanceMirrors: string[];
```

- *Type:* string[]

npm registries that mirror registry.npmjs.org, attestations included, so mise verifies provenance through them.

---

##### `shellOut`<sup>Optional</sup> <a name="shellOut" id="mise-projen.SettingsNpm.property.shellOut"></a>

```typescript
public readonly shellOut: boolean;
```

- *Type:* boolean

Use the npm CLI instead of mise's built-in client for `npm:` version metadata and default installs.

---

### SettingsOci <a name="SettingsOci" id="mise-projen.SettingsOci"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsOci.Initializer"></a>

```typescript
import { SettingsOci } from 'mise-projen'

const settingsOci: SettingsOci = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsOci.property.defaultFrom">defaultFrom</a></code> | <code>string</code> | [experimental] Base image for `mise oci` builds when neither `[oci].from` nor `--from` sets one. |
| <code><a href="#mise-projen.SettingsOci.property.defaultMountPoint">defaultMountPoint</a></code> | <code>string</code> | [experimental] Directory inside `mise oci` images that holds tool installs, unless `[oci].mount_point` sets one. |
| <code><a href="#mise-projen.SettingsOci.property.insecureRegistries">insecureRegistries</a></code> | <code>string[]</code> | Registries, as `host` or `host:port`, that mise contacts over plain HTTP instead of HTTPS. |

---

##### `defaultFrom`<sup>Optional</sup> <a name="defaultFrom" id="mise-projen.SettingsOci.property.defaultFrom"></a>

```typescript
public readonly defaultFrom: string;
```

- *Type:* string

[experimental] Base image for `mise oci` builds when neither `[oci].from` nor `--from` sets one.

---

##### `defaultMountPoint`<sup>Optional</sup> <a name="defaultMountPoint" id="mise-projen.SettingsOci.property.defaultMountPoint"></a>

```typescript
public readonly defaultMountPoint: string;
```

- *Type:* string

[experimental] Directory inside `mise oci` images that holds tool installs, unless `[oci].mount_point` sets one.

---

##### `insecureRegistries`<sup>Optional</sup> <a name="insecureRegistries" id="mise-projen.SettingsOci.property.insecureRegistries"></a>

```typescript
public readonly insecureRegistries: string[];
```

- *Type:* string[]

Registries, as `host` or `host:port`, that mise contacts over plain HTTP instead of HTTPS.

---

### SettingsOtel <a name="SettingsOtel" id="mise-projen.SettingsOtel"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsOtel.Initializer"></a>

```typescript
import { SettingsOtel } from 'mise-projen'

const settingsOtel: SettingsOtel = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsOtel.property.enabled">enabled</a></code> | <code>boolean</code> | [experimental] Export OpenTelemetry traces of `mise run`. |
| <code><a href="#mise-projen.SettingsOtel.property.logs">logs</a></code> | <code>boolean</code> | [experimental] Export each line of task stdout and stderr as an OpenTelemetry log record. |

---

##### `enabled`<sup>Optional</sup> <a name="enabled" id="mise-projen.SettingsOtel.property.enabled"></a>

```typescript
public readonly enabled: boolean;
```

- *Type:* boolean

[experimental] Export OpenTelemetry traces of `mise run`.

---

##### `logs`<sup>Optional</sup> <a name="logs" id="mise-projen.SettingsOtel.property.logs"></a>

```typescript
public readonly logs: boolean;
```

- *Type:* boolean

[experimental] Export each line of task stdout and stderr as an OpenTelemetry log record.

---

### SettingsPackslip <a name="SettingsPackslip" id="mise-projen.SettingsPackslip"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsPackslip.Initializer"></a>

```typescript
import { SettingsPackslip } from 'mise-projen'

const settingsPackslip: SettingsPackslip = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsPackslip.property.compinit">compinit</a></code> | <code>boolean</code> | Let zsh activation run `compinit -i` to register packslip completions when `compdef` is not defined yet. |
| <code><a href="#mise-projen.SettingsPackslip.property.exec">exec</a></code> | <code>boolean</code> | Let packslip tools run their own executable at install time to generate resources, such as an agent skill. |
| <code><a href="#mise-projen.SettingsPackslip.property.stampers">stampers</a></code> | <code>string[]</code> | Hosts that must approve a packslip release before mise lists or installs it, each as `host=PIN`. |

---

##### `compinit`<sup>Optional</sup> <a name="compinit" id="mise-projen.SettingsPackslip.property.compinit"></a>

```typescript
public readonly compinit: boolean;
```

- *Type:* boolean

Let zsh activation run `compinit -i` to register packslip completions when `compdef` is not defined yet.

---

##### `exec`<sup>Optional</sup> <a name="exec" id="mise-projen.SettingsPackslip.property.exec"></a>

```typescript
public readonly exec: boolean;
```

- *Type:* boolean

Let packslip tools run their own executable at install time to generate resources, such as an agent skill.

---

##### `stampers`<sup>Optional</sup> <a name="stampers" id="mise-projen.SettingsPackslip.property.stampers"></a>

```typescript
public readonly stampers: string[];
```

- *Type:* string[]

Hosts that must approve a packslip release before mise lists or installs it, each as `host=PIN`.

---

### SettingsPipx <a name="SettingsPipx" id="mise-projen.SettingsPipx"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsPipx.Initializer"></a>

```typescript
import { SettingsPipx } from 'mise-projen'

const settingsPipx: SettingsPipx = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsPipx.property.registryUrl">registryUrl</a></code> | <code>string</code> | Older name for `pypi.registry_url`. |
| <code><a href="#mise-projen.SettingsPipx.property.uvx">uvx</a></code> | <code>boolean</code> | Older name for `pypi.uvx`. |

---

##### `registryUrl`<sup>Optional</sup> <a name="registryUrl" id="mise-projen.SettingsPipx.property.registryUrl"></a>

```typescript
public readonly registryUrl: string;
```

- *Type:* string

Older name for `pypi.registry_url`.

---

##### `uvx`<sup>Optional</sup> <a name="uvx" id="mise-projen.SettingsPipx.property.uvx"></a>

```typescript
public readonly uvx: boolean;
```

- *Type:* boolean

Older name for `pypi.uvx`.

---

### SettingsPrune <a name="SettingsPrune" id="mise-projen.SettingsPrune"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsPrune.Initializer"></a>

```typescript
import { SettingsPrune } from 'mise-projen'

const settingsPrune: SettingsPrune = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsPrune.property.exclude">exclude</a></code> | <code>string[]</code> | Tools that `mise prune` never removes, such as `node` or `aqua:BurntSushi/ripgrep`. |
| <code><a href="#mise-projen.SettingsPrune.property.forgetUnusedAfter">forgetUnusedAfter</a></code> | <code>string</code> | Forget a tracked config or tool stub that no mise command has loaded for this long. |

---

##### `exclude`<sup>Optional</sup> <a name="exclude" id="mise-projen.SettingsPrune.property.exclude"></a>

```typescript
public readonly exclude: string[];
```

- *Type:* string[]

Tools that `mise prune` never removes, such as `node` or `aqua:BurntSushi/ripgrep`.

---

##### `forgetUnusedAfter`<sup>Optional</sup> <a name="forgetUnusedAfter" id="mise-projen.SettingsPrune.property.forgetUnusedAfter"></a>

```typescript
public readonly forgetUnusedAfter: string;
```

- *Type:* string

Forget a tracked config or tool stub that no mise command has loaded for this long.

---

### SettingsPypi <a name="SettingsPypi" id="mise-projen.SettingsPypi"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsPypi.Initializer"></a>

```typescript
import { SettingsPypi } from 'mise-projen'

const settingsPypi: SettingsPypi = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsPypi.property.keyringProvider">keyringProvider</a></code> | <code><a href="#mise-projen.SettingsPypiKeyringProvider">SettingsPypiKeyringProvider</a></code> | Read a `pypi:` index password from a `keyring` command when the index URL names a user but no password. |
| <code><a href="#mise-projen.SettingsPypi.property.registryUrl">registryUrl</a></code> | <code>string</code> | Package index URL that `pypi:` tools list versions from, with `{}` in place of the package name. |
| <code><a href="#mise-projen.SettingsPypi.property.uvx">uvx</a></code> | <code>boolean</code> | Install `pypi:` tools with uv when uv is available, and with pipx otherwise. |

---

##### `keyringProvider`<sup>Optional</sup> <a name="keyringProvider" id="mise-projen.SettingsPypi.property.keyringProvider"></a>

```typescript
public readonly keyringProvider: SettingsPypiKeyringProvider;
```

- *Type:* <a href="#mise-projen.SettingsPypiKeyringProvider">SettingsPypiKeyringProvider</a>

Read a `pypi:` index password from a `keyring` command when the index URL names a user but no password.

---

##### `registryUrl`<sup>Optional</sup> <a name="registryUrl" id="mise-projen.SettingsPypi.property.registryUrl"></a>

```typescript
public readonly registryUrl: string;
```

- *Type:* string

Package index URL that `pypi:` tools list versions from, with `{}` in place of the package name.

---

##### `uvx`<sup>Optional</sup> <a name="uvx" id="mise-projen.SettingsPypi.property.uvx"></a>

```typescript
public readonly uvx: boolean;
```

- *Type:* boolean

Install `pypi:` tools with uv when uv is available, and with pipx otherwise.

---

### SettingsPython <a name="SettingsPython" id="mise-projen.SettingsPython"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsPython.Initializer"></a>

```typescript
import { SettingsPython } from 'mise-projen'

const settingsPython: SettingsPython = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsPython.property.compile">compile</a></code> | <code>boolean</code> | Compile Python from source with python-build instead of using a precompiled build. |
| <code><a href="#mise-projen.SettingsPython.property.defaultPackagesFile">defaultPackagesFile</a></code> | <code>string</code> | [deprecated] Requirements file that mise installs with pip into each new Python version. |
| <code><a href="#mise-projen.SettingsPython.property.githubAttestations">githubAttestations</a></code> | <code>boolean</code> | Verify GitHub artifact attestations of precompiled Python builds from python-build-standalone. |
| <code><a href="#mise-projen.SettingsPython.property.patchesDirectory">patchesDirectory</a></code> | <code>string</code> | Directory of per-version patches for the Python versions that python-build compiles. |
| <code><a href="#mise-projen.SettingsPython.property.patchUrl">patchUrl</a></code> | <code>string</code> | URL of a patch that python-build applies to every Python version it compiles. |
| <code><a href="#mise-projen.SettingsPython.property.precompiledArch">precompiledArch</a></code> | <code>string</code> | Architecture of the python-build-standalone build that mise downloads, such as `x86_64_v3` or `aarch64`. |
| <code><a href="#mise-projen.SettingsPython.property.precompiledFlavor">precompiledFlavor</a></code> | <code>string</code> | Build flavor of python-build-standalone to download, such as `install_only` or `freethreaded-install_only_stripped`. |
| <code><a href="#mise-projen.SettingsPython.property.precompiledOs">precompiledOs</a></code> | <code>string</code> | OS part of the python-build-standalone build name that mise downloads, such as `unknown-linux-musl`. |
| <code><a href="#mise-projen.SettingsPython.property.pyenvRepo">pyenvRepo</a></code> | <code>string</code> | Git repository that mise clones pyenv from to get python-build. |
| <code><a href="#mise-projen.SettingsPython.property.uvVenvAuto">uvVenvAuto</a></code> | <code><a href="#mise-projen.SettingsPythonUvVenvAuto">SettingsPythonUvVenvAuto</a></code> | Activate, and optionally create, the virtualenv of the uv project around the current directory. |
| <code><a href="#mise-projen.SettingsPython.property.uvVenvCreateArgs">uvVenvCreateArgs</a></code> | <code>string[]</code> | Arguments for `uv venv` when mise creates a virtualenv with uv. |
| <code><a href="#mise-projen.SettingsPython.property.venvCreateArgs">venvCreateArgs</a></code> | <code>string[]</code> | Arguments for `python -m venv` when `_.python.venv` creates a virtualenv without uv. |
| <code><a href="#mise-projen.SettingsPython.property.venvStdlib">venvStdlib</a></code> | <code>boolean</code> | Create `_.python.venv` virtualenvs with `python -m venv` even when uv is installed. |

---

##### `compile`<sup>Optional</sup> <a name="compile" id="mise-projen.SettingsPython.property.compile"></a>

```typescript
public readonly compile: boolean;
```

- *Type:* boolean

Compile Python from source with python-build instead of using a precompiled build.

---

##### `defaultPackagesFile`<sup>Optional</sup> <a name="defaultPackagesFile" id="mise-projen.SettingsPython.property.defaultPackagesFile"></a>

```typescript
public readonly defaultPackagesFile: string;
```

- *Type:* string

[deprecated] Requirements file that mise installs with pip into each new Python version.

---

##### `githubAttestations`<sup>Optional</sup> <a name="githubAttestations" id="mise-projen.SettingsPython.property.githubAttestations"></a>

```typescript
public readonly githubAttestations: boolean;
```

- *Type:* boolean

Verify GitHub artifact attestations of precompiled Python builds from python-build-standalone.

---

##### `patchesDirectory`<sup>Optional</sup> <a name="patchesDirectory" id="mise-projen.SettingsPython.property.patchesDirectory"></a>

```typescript
public readonly patchesDirectory: string;
```

- *Type:* string

Directory of per-version patches for the Python versions that python-build compiles.

---

##### `patchUrl`<sup>Optional</sup> <a name="patchUrl" id="mise-projen.SettingsPython.property.patchUrl"></a>

```typescript
public readonly patchUrl: string;
```

- *Type:* string

URL of a patch that python-build applies to every Python version it compiles.

---

##### `precompiledArch`<sup>Optional</sup> <a name="precompiledArch" id="mise-projen.SettingsPython.property.precompiledArch"></a>

```typescript
public readonly precompiledArch: string;
```

- *Type:* string

Architecture of the python-build-standalone build that mise downloads, such as `x86_64_v3` or `aarch64`.

---

##### `precompiledFlavor`<sup>Optional</sup> <a name="precompiledFlavor" id="mise-projen.SettingsPython.property.precompiledFlavor"></a>

```typescript
public readonly precompiledFlavor: string;
```

- *Type:* string

Build flavor of python-build-standalone to download, such as `install_only` or `freethreaded-install_only_stripped`.

---

##### `precompiledOs`<sup>Optional</sup> <a name="precompiledOs" id="mise-projen.SettingsPython.property.precompiledOs"></a>

```typescript
public readonly precompiledOs: string;
```

- *Type:* string

OS part of the python-build-standalone build name that mise downloads, such as `unknown-linux-musl`.

---

##### `pyenvRepo`<sup>Optional</sup> <a name="pyenvRepo" id="mise-projen.SettingsPython.property.pyenvRepo"></a>

```typescript
public readonly pyenvRepo: string;
```

- *Type:* string

Git repository that mise clones pyenv from to get python-build.

---

##### `uvVenvAuto`<sup>Optional</sup> <a name="uvVenvAuto" id="mise-projen.SettingsPython.property.uvVenvAuto"></a>

```typescript
public readonly uvVenvAuto: SettingsPythonUvVenvAuto;
```

- *Type:* <a href="#mise-projen.SettingsPythonUvVenvAuto">SettingsPythonUvVenvAuto</a>

Activate, and optionally create, the virtualenv of the uv project around the current directory.

---

##### `uvVenvCreateArgs`<sup>Optional</sup> <a name="uvVenvCreateArgs" id="mise-projen.SettingsPython.property.uvVenvCreateArgs"></a>

```typescript
public readonly uvVenvCreateArgs: string[];
```

- *Type:* string[]

Arguments for `uv venv` when mise creates a virtualenv with uv.

---

##### `venvCreateArgs`<sup>Optional</sup> <a name="venvCreateArgs" id="mise-projen.SettingsPython.property.venvCreateArgs"></a>

```typescript
public readonly venvCreateArgs: string[];
```

- *Type:* string[]

Arguments for `python -m venv` when `_.python.venv` creates a virtualenv without uv.

---

##### `venvStdlib`<sup>Optional</sup> <a name="venvStdlib" id="mise-projen.SettingsPython.property.venvStdlib"></a>

```typescript
public readonly venvStdlib: boolean;
```

- *Type:* boolean

Create `_.python.venv` virtualenvs with `python -m venv` even when uv is installed.

---

### SettingsRuby <a name="SettingsRuby" id="mise-projen.SettingsRuby"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsRuby.Initializer"></a>

```typescript
import { SettingsRuby } from 'mise-projen'

const settingsRuby: SettingsRuby = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsRuby.property.applyPatches">applyPatches</a></code> | <code>string</code> | Patch files or URLs to apply to the Ruby source before compiling it, one per line. |
| <code><a href="#mise-projen.SettingsRuby.property.compile">compile</a></code> | <code>boolean</code> | Compile Ruby from source instead of using a precompiled build. |
| <code><a href="#mise-projen.SettingsRuby.property.defaultPackagesFile">defaultPackagesFile</a></code> | <code>string</code> | [deprecated] File listing gems to install into each new Ruby version. |
| <code><a href="#mise-projen.SettingsRuby.property.githubAttestations">githubAttestations</a></code> | <code>boolean</code> | Verify GitHub artifact attestations of precompiled Ruby builds. |
| <code><a href="#mise-projen.SettingsRuby.property.precompiledArch">precompiledArch</a></code> | <code>string</code> | Architecture name of precompiled Ruby builds, such as `x86_64` or `arm64`, used with `ruby.precompiled_os`. |
| <code><a href="#mise-projen.SettingsRuby.property.precompiledOs">precompiledOs</a></code> | <code>string</code> | OS name of precompiled Ruby builds, such as `linux`, used with `ruby.precompiled_arch`. |
| <code><a href="#mise-projen.SettingsRuby.property.precompiledUrl">precompiledUrl</a></code> | <code>string</code> | GitHub repository, as `owner/repo`, or URL template that mise downloads precompiled Ruby builds from. |
| <code><a href="#mise-projen.SettingsRuby.property.rubyBuildCliOpts">rubyBuildCliOpts</a></code> | <code>string</code> | Options for ruby-build itself, such as `--keep`, passed before the version and install directory. |
| <code><a href="#mise-projen.SettingsRuby.property.rubyBuildOpts">rubyBuildOpts</a></code> | <code>string</code> | Arguments for Ruby's `configure`, such as `--enable-yjit`, passed through ruby-build. |
| <code><a href="#mise-projen.SettingsRuby.property.rubyBuildRepo">rubyBuildRepo</a></code> | <code>string</code> | Git repository or ZIP archive URL that mise gets ruby-build from. |
| <code><a href="#mise-projen.SettingsRuby.property.rubyInstall">rubyInstall</a></code> | <code>boolean</code> | Compile Ruby with ruby-install instead of ruby-build. |
| <code><a href="#mise-projen.SettingsRuby.property.rubyInstallOpts">rubyInstallOpts</a></code> | <code>string</code> | Arguments for Ruby's `configure`, passed through ruby-install. |
| <code><a href="#mise-projen.SettingsRuby.property.rubyInstallRepo">rubyInstallRepo</a></code> | <code>string</code> | Git repository or ZIP archive URL that mise gets ruby-install from. |
| <code><a href="#mise-projen.SettingsRuby.property.verboseInstall">verboseInstall</a></code> | <code>boolean</code> | Show ruby-build's full output while compiling Ruby. |

---

##### `applyPatches`<sup>Optional</sup> <a name="applyPatches" id="mise-projen.SettingsRuby.property.applyPatches"></a>

```typescript
public readonly applyPatches: string;
```

- *Type:* string

Patch files or URLs to apply to the Ruby source before compiling it, one per line.

---

##### `compile`<sup>Optional</sup> <a name="compile" id="mise-projen.SettingsRuby.property.compile"></a>

```typescript
public readonly compile: boolean;
```

- *Type:* boolean

Compile Ruby from source instead of using a precompiled build.

---

##### `defaultPackagesFile`<sup>Optional</sup> <a name="defaultPackagesFile" id="mise-projen.SettingsRuby.property.defaultPackagesFile"></a>

```typescript
public readonly defaultPackagesFile: string;
```

- *Type:* string

[deprecated] File listing gems to install into each new Ruby version.

---

##### `githubAttestations`<sup>Optional</sup> <a name="githubAttestations" id="mise-projen.SettingsRuby.property.githubAttestations"></a>

```typescript
public readonly githubAttestations: boolean;
```

- *Type:* boolean

Verify GitHub artifact attestations of precompiled Ruby builds.

---

##### `precompiledArch`<sup>Optional</sup> <a name="precompiledArch" id="mise-projen.SettingsRuby.property.precompiledArch"></a>

```typescript
public readonly precompiledArch: string;
```

- *Type:* string

Architecture name of precompiled Ruby builds, such as `x86_64` or `arm64`, used with `ruby.precompiled_os`.

---

##### `precompiledOs`<sup>Optional</sup> <a name="precompiledOs" id="mise-projen.SettingsRuby.property.precompiledOs"></a>

```typescript
public readonly precompiledOs: string;
```

- *Type:* string

OS name of precompiled Ruby builds, such as `linux`, used with `ruby.precompiled_arch`.

---

##### `precompiledUrl`<sup>Optional</sup> <a name="precompiledUrl" id="mise-projen.SettingsRuby.property.precompiledUrl"></a>

```typescript
public readonly precompiledUrl: string;
```

- *Type:* string

GitHub repository, as `owner/repo`, or URL template that mise downloads precompiled Ruby builds from.

---

##### `rubyBuildCliOpts`<sup>Optional</sup> <a name="rubyBuildCliOpts" id="mise-projen.SettingsRuby.property.rubyBuildCliOpts"></a>

```typescript
public readonly rubyBuildCliOpts: string;
```

- *Type:* string

Options for ruby-build itself, such as `--keep`, passed before the version and install directory.

---

##### `rubyBuildOpts`<sup>Optional</sup> <a name="rubyBuildOpts" id="mise-projen.SettingsRuby.property.rubyBuildOpts"></a>

```typescript
public readonly rubyBuildOpts: string;
```

- *Type:* string

Arguments for Ruby's `configure`, such as `--enable-yjit`, passed through ruby-build.

---

##### `rubyBuildRepo`<sup>Optional</sup> <a name="rubyBuildRepo" id="mise-projen.SettingsRuby.property.rubyBuildRepo"></a>

```typescript
public readonly rubyBuildRepo: string;
```

- *Type:* string

Git repository or ZIP archive URL that mise gets ruby-build from.

---

##### `rubyInstall`<sup>Optional</sup> <a name="rubyInstall" id="mise-projen.SettingsRuby.property.rubyInstall"></a>

```typescript
public readonly rubyInstall: boolean;
```

- *Type:* boolean

Compile Ruby with ruby-install instead of ruby-build.

---

##### `rubyInstallOpts`<sup>Optional</sup> <a name="rubyInstallOpts" id="mise-projen.SettingsRuby.property.rubyInstallOpts"></a>

```typescript
public readonly rubyInstallOpts: string;
```

- *Type:* string

Arguments for Ruby's `configure`, passed through ruby-install.

---

##### `rubyInstallRepo`<sup>Optional</sup> <a name="rubyInstallRepo" id="mise-projen.SettingsRuby.property.rubyInstallRepo"></a>

```typescript
public readonly rubyInstallRepo: string;
```

- *Type:* string

Git repository or ZIP archive URL that mise gets ruby-install from.

---

##### `verboseInstall`<sup>Optional</sup> <a name="verboseInstall" id="mise-projen.SettingsRuby.property.verboseInstall"></a>

```typescript
public readonly verboseInstall: boolean;
```

- *Type:* boolean

Show ruby-build's full output while compiling Ruby.

---

### SettingsRust <a name="SettingsRust" id="mise-projen.SettingsRust"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsRust.Initializer"></a>

```typescript
import { SettingsRust } from 'mise-projen'

const settingsRust: SettingsRust = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsRust.property.cargoHome">cargoHome</a></code> | <code>string</code> | Directory used as `CARGO_HOME` for the Rust toolchains that mise manages. |
| <code><a href="#mise-projen.SettingsRust.property.defaultHost">defaultHost</a></code> | <code>string</code> | Host triple that mise passes to `rustup init` as `--default-host`. |
| <code><a href="#mise-projen.SettingsRust.property.rustupHome">rustupHome</a></code> | <code>string</code> | Directory used as `RUSTUP_HOME` for the Rust toolchains that mise manages. |

---

##### `cargoHome`<sup>Optional</sup> <a name="cargoHome" id="mise-projen.SettingsRust.property.cargoHome"></a>

```typescript
public readonly cargoHome: string;
```

- *Type:* string

Directory used as `CARGO_HOME` for the Rust toolchains that mise manages.

---

##### `defaultHost`<sup>Optional</sup> <a name="defaultHost" id="mise-projen.SettingsRust.property.defaultHost"></a>

```typescript
public readonly defaultHost: string;
```

- *Type:* string

Host triple that mise passes to `rustup init` as `--default-host`.

---

##### `rustupHome`<sup>Optional</sup> <a name="rustupHome" id="mise-projen.SettingsRust.property.rustupHome"></a>

```typescript
public readonly rustupHome: string;
```

- *Type:* string

Directory used as `RUSTUP_HOME` for the Rust toolchains that mise manages.

---

### SettingsSandbox <a name="SettingsSandbox" id="mise-projen.SettingsSandbox"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsSandbox.Initializer"></a>

```typescript
import { SettingsSandbox } from 'mise-projen'

const settingsSandbox: SettingsSandbox = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsSandbox.property.denyAll">denyAll</a></code> | <code>boolean</code> | Deny filesystem access, network access and inherited environment variables by default for `mise run` and `mise exec`. |
| <code><a href="#mise-projen.SettingsSandbox.property.denyEnv">denyEnv</a></code> | <code>boolean</code> | Deny environment variable inheritance by default for `mise run` and `mise exec`. |
| <code><a href="#mise-projen.SettingsSandbox.property.denyNet">denyNet</a></code> | <code>boolean</code> | Deny network access by default for `mise run` and `mise exec`. |
| <code><a href="#mise-projen.SettingsSandbox.property.denyRead">denyRead</a></code> | <code>boolean</code> | Deny filesystem reads by default for `mise run` and `mise exec`. |
| <code><a href="#mise-projen.SettingsSandbox.property.denyWrite">denyWrite</a></code> | <code>boolean</code> | Deny filesystem writes by default for `mise run` and `mise exec`. |

---

##### `denyAll`<sup>Optional</sup> <a name="denyAll" id="mise-projen.SettingsSandbox.property.denyAll"></a>

```typescript
public readonly denyAll: boolean;
```

- *Type:* boolean

Deny filesystem access, network access and inherited environment variables by default for `mise run` and `mise exec`.

---

##### `denyEnv`<sup>Optional</sup> <a name="denyEnv" id="mise-projen.SettingsSandbox.property.denyEnv"></a>

```typescript
public readonly denyEnv: boolean;
```

- *Type:* boolean

Deny environment variable inheritance by default for `mise run` and `mise exec`.

---

##### `denyNet`<sup>Optional</sup> <a name="denyNet" id="mise-projen.SettingsSandbox.property.denyNet"></a>

```typescript
public readonly denyNet: boolean;
```

- *Type:* boolean

Deny network access by default for `mise run` and `mise exec`.

---

##### `denyRead`<sup>Optional</sup> <a name="denyRead" id="mise-projen.SettingsSandbox.property.denyRead"></a>

```typescript
public readonly denyRead: boolean;
```

- *Type:* boolean

Deny filesystem reads by default for `mise run` and `mise exec`.

---

##### `denyWrite`<sup>Optional</sup> <a name="denyWrite" id="mise-projen.SettingsSandbox.property.denyWrite"></a>

```typescript
public readonly denyWrite: boolean;
```

- *Type:* boolean

Deny filesystem writes by default for `mise run` and `mise exec`.

---

### SettingsSelfUpdate <a name="SettingsSelfUpdate" id="mise-projen.SettingsSelfUpdate"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsSelfUpdate.Initializer"></a>

```typescript
import { SettingsSelfUpdate } from 'mise-projen'

const settingsSelfUpdate: SettingsSelfUpdate = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsSelfUpdate.property.apiUrl">apiUrl</a></code> | <code>string</code> | GitHub API base URL that `mise self-update` gets mise releases from. |
| <code><a href="#mise-projen.SettingsSelfUpdate.property.auto">auto</a></code> | <code><a href="#mise-projen.SettingsSelfUpdateAuto">SettingsSelfUpdateAuto</a></code> | Update mise automatically before running eligible commands. |
| <code><a href="#mise-projen.SettingsSelfUpdate.property.checkDuration">checkDuration</a></code> | <code>string</code> | How often automatic updates check for a new mise release when `self_update.auto = true`. |
| <code><a href="#mise-projen.SettingsSelfUpdate.property.minimumReleaseAge">minimumReleaseAge</a></code> | <code>string</code> | Skip mise releases published more recently than this, for `mise self-update` and automatic updates. |
| <code><a href="#mise-projen.SettingsSelfUpdate.property.repository">repository</a></code> | <code>string</code> | GitHub repository, as `owner/repo`, that mise gets its own releases from. |

---

##### `apiUrl`<sup>Optional</sup> <a name="apiUrl" id="mise-projen.SettingsSelfUpdate.property.apiUrl"></a>

```typescript
public readonly apiUrl: string;
```

- *Type:* string

GitHub API base URL that `mise self-update` gets mise releases from.

---

##### `auto`<sup>Optional</sup> <a name="auto" id="mise-projen.SettingsSelfUpdate.property.auto"></a>

```typescript
public readonly auto: SettingsSelfUpdateAuto;
```

- *Type:* <a href="#mise-projen.SettingsSelfUpdateAuto">SettingsSelfUpdateAuto</a>

Update mise automatically before running eligible commands.

---

##### `checkDuration`<sup>Optional</sup> <a name="checkDuration" id="mise-projen.SettingsSelfUpdate.property.checkDuration"></a>

```typescript
public readonly checkDuration: string;
```

- *Type:* string

How often automatic updates check for a new mise release when `self_update.auto = true`.

---

##### `minimumReleaseAge`<sup>Optional</sup> <a name="minimumReleaseAge" id="mise-projen.SettingsSelfUpdate.property.minimumReleaseAge"></a>

```typescript
public readonly minimumReleaseAge: string;
```

- *Type:* string

Skip mise releases published more recently than this, for `mise self-update` and automatic updates.

---

##### `repository`<sup>Optional</sup> <a name="repository" id="mise-projen.SettingsSelfUpdate.property.repository"></a>

```typescript
public readonly repository: string;
```

- *Type:* string

GitHub repository, as `owner/repo`, that mise gets its own releases from.

---

### SettingsShims <a name="SettingsShims" id="mise-projen.SettingsShims"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsShims.Initializer"></a>

```typescript
import { SettingsShims } from 'mise-projen'

const settingsShims: SettingsShims = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsShims.property.exclude">exclude</a></code> | <code>string[]</code> | Command names that mise never creates shims for, so they resolve to whatever else is on `PATH`. |
| <code><a href="#mise-projen.SettingsShims.property.fallbackToInstalled">fallbackToInstalled</a></code> | <code>boolean</code> | Let a shim run the latest installed version of a tool that no config file selects. |
| <code><a href="#mise-projen.SettingsShims.property.untrustedConfig">untrustedConfig</a></code> | <code><a href="#mise-projen.SettingsShimsUntrustedConfig">SettingsShimsUntrustedConfig</a></code> | What a shim does when it cannot load a config because it is not trusted: `error` or `skip`. |
| <code><a href="#mise-projen.SettingsShims.property.wrapperCache">wrapperCache</a></code> | <code>boolean</code> | Let a command wrapper in an activated shell run again without loading the config. |

---

##### `exclude`<sup>Optional</sup> <a name="exclude" id="mise-projen.SettingsShims.property.exclude"></a>

```typescript
public readonly exclude: string[];
```

- *Type:* string[]

Command names that mise never creates shims for, so they resolve to whatever else is on `PATH`.

---

##### `fallbackToInstalled`<sup>Optional</sup> <a name="fallbackToInstalled" id="mise-projen.SettingsShims.property.fallbackToInstalled"></a>

```typescript
public readonly fallbackToInstalled: boolean;
```

- *Type:* boolean

Let a shim run the latest installed version of a tool that no config file selects.

---

##### `untrustedConfig`<sup>Optional</sup> <a name="untrustedConfig" id="mise-projen.SettingsShims.property.untrustedConfig"></a>

```typescript
public readonly untrustedConfig: SettingsShimsUntrustedConfig;
```

- *Type:* <a href="#mise-projen.SettingsShimsUntrustedConfig">SettingsShimsUntrustedConfig</a>

What a shim does when it cannot load a config because it is not trusted: `error` or `skip`.

---

##### `wrapperCache`<sup>Optional</sup> <a name="wrapperCache" id="mise-projen.SettingsShims.property.wrapperCache"></a>

```typescript
public readonly wrapperCache: boolean;
```

- *Type:* boolean

Let a command wrapper in an activated shell run again without loading the config.

---

### SettingsSkills <a name="SettingsSkills" id="mise-projen.SettingsSkills"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsSkills.Initializer"></a>

```typescript
import { SettingsSkills } from 'mise-projen'

const settingsSkills: SettingsSkills = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsSkills.property.autoSync">autoSync</a></code> | <code>boolean</code> | Link the active tools' agent skills into the project after `mise install`, `mise use`, and `mise upgrade`. |
| <code><a href="#mise-projen.SettingsSkills.property.builtin">builtin</a></code> | <code>boolean</code> | Offer mise's own agent skill, which holds this version's documentation and tells an agent how to read and change config and tasks. |
| <code><a href="#mise-projen.SettingsSkills.property.dir">dir</a></code> | <code>string</code> | Where `mise skills sync` links skills: a path under the project root, or under the home directory with `--global`. |
| <code><a href="#mise-projen.SettingsSkills.property.dirs">dirs</a></code> | <code>string[]</code> | Several directories for `mise skills sync` to link skills into, in place of `skills.dir`. |
| <code><a href="#mise-projen.SettingsSkills.property.fetch">fetch</a></code> | <code>boolean</code> | Fetch the agent skills a tool's packslip or `[skills]` declares. |
| <code><a href="#mise-projen.SettingsSkills.property.globalDirs">globalDirs</a></code> | <code>string[]</code> | The directories under your home directory for global skills, where they differ from a project's. |
| <code><a href="#mise-projen.SettingsSkills.property.prune">prune</a></code> | <code>boolean</code> | Remove links mise made for skills that are no longer active, on every `mise skills sync`. |

---

##### `autoSync`<sup>Optional</sup> <a name="autoSync" id="mise-projen.SettingsSkills.property.autoSync"></a>

```typescript
public readonly autoSync: boolean;
```

- *Type:* boolean

Link the active tools' agent skills into the project after `mise install`, `mise use`, and `mise upgrade`.

---

##### `builtin`<sup>Optional</sup> <a name="builtin" id="mise-projen.SettingsSkills.property.builtin"></a>

```typescript
public readonly builtin: boolean;
```

- *Type:* boolean

Offer mise's own agent skill, which holds this version's documentation and tells an agent how to read and change config and tasks.

---

##### `dir`<sup>Optional</sup> <a name="dir" id="mise-projen.SettingsSkills.property.dir"></a>

```typescript
public readonly dir: string;
```

- *Type:* string

Where `mise skills sync` links skills: a path under the project root, or under the home directory with `--global`.

---

##### `dirs`<sup>Optional</sup> <a name="dirs" id="mise-projen.SettingsSkills.property.dirs"></a>

```typescript
public readonly dirs: string[];
```

- *Type:* string[]

Several directories for `mise skills sync` to link skills into, in place of `skills.dir`.

---

##### `fetch`<sup>Optional</sup> <a name="fetch" id="mise-projen.SettingsSkills.property.fetch"></a>

```typescript
public readonly fetch: boolean;
```

- *Type:* boolean

Fetch the agent skills a tool's packslip or `[skills]` declares.

---

##### `globalDirs`<sup>Optional</sup> <a name="globalDirs" id="mise-projen.SettingsSkills.property.globalDirs"></a>

```typescript
public readonly globalDirs: string[];
```

- *Type:* string[]

The directories under your home directory for global skills, where they differ from a project's.

---

##### `prune`<sup>Optional</sup> <a name="prune" id="mise-projen.SettingsSkills.property.prune"></a>

```typescript
public readonly prune: boolean;
```

- *Type:* boolean

Remove links mise made for skills that are no longer active, on every `mise skills sync`.

---

### SettingsSops <a name="SettingsSops" id="mise-projen.SettingsSops"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsSops.Initializer"></a>

```typescript
import { SettingsSops } from 'mise-projen'

const settingsSops: SettingsSops = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsSops.property.ageKey">ageKey</a></code> | <code>string</code> | Private age key for decrypting SOPS files, used before any other key source. |
| <code><a href="#mise-projen.SettingsSops.property.ageKeyFile">ageKeyFile</a></code> | <code>string</code> | Path of an age key file for decrypting SOPS files, used after `sops.age_key` and before `SOPS_AGE_KEY_FILE`. |
| <code><a href="#mise-projen.SettingsSops.property.ageRecipients">ageRecipients</a></code> | <code>string</code> | [deprecated] Has no effect; |
| <code><a href="#mise-projen.SettingsSops.property.rops">rops</a></code> | <code>boolean</code> | Decrypt SOPS files with mise's built-in rops library instead of the `sops` CLI. |
| <code><a href="#mise-projen.SettingsSops.property.strict">strict</a></code> | <code>boolean</code> | Fail when a SOPS file cannot be decrypted, instead of skipping it. |

---

##### `ageKey`<sup>Optional</sup> <a name="ageKey" id="mise-projen.SettingsSops.property.ageKey"></a>

```typescript
public readonly ageKey: string;
```

- *Type:* string

Private age key for decrypting SOPS files, used before any other key source.

---

##### `ageKeyFile`<sup>Optional</sup> <a name="ageKeyFile" id="mise-projen.SettingsSops.property.ageKeyFile"></a>

```typescript
public readonly ageKeyFile: string;
```

- *Type:* string

Path of an age key file for decrypting SOPS files, used after `sops.age_key` and before `SOPS_AGE_KEY_FILE`.

---

##### `ageRecipients`<sup>Optional</sup> <a name="ageRecipients" id="mise-projen.SettingsSops.property.ageRecipients"></a>

```typescript
public readonly ageRecipients: string;
```

- *Type:* string

[deprecated] Has no effect;

mise does not encrypt sops files.

---

##### `rops`<sup>Optional</sup> <a name="rops" id="mise-projen.SettingsSops.property.rops"></a>

```typescript
public readonly rops: boolean;
```

- *Type:* boolean

Decrypt SOPS files with mise's built-in rops library instead of the `sops` CLI.

---

##### `strict`<sup>Optional</sup> <a name="strict" id="mise-projen.SettingsSops.property.strict"></a>

```typescript
public readonly strict: boolean;
```

- *Type:* boolean

Fail when a SOPS file cannot be decrypted, instead of skipping it.

---

### SettingsSpm <a name="SettingsSpm" id="mise-projen.SettingsSpm"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsSpm.Initializer"></a>

```typescript
import { SettingsSpm } from 'mise-projen'

const settingsSpm: SettingsSpm = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsSpm.property.artifactbundleOnly">artifactbundleOnly</a></code> | <code>boolean</code> | Install `spm:` tools only from prebuilt artifact bundles, and fail instead of building from source. |

---

##### `artifactbundleOnly`<sup>Optional</sup> <a name="artifactbundleOnly" id="mise-projen.SettingsSpm.property.artifactbundleOnly"></a>

```typescript
public readonly artifactbundleOnly: boolean;
```

- *Type:* boolean

Install `spm:` tools only from prebuilt artifact bundles, and fail instead of building from source.

---

### SettingsStatus <a name="SettingsStatus" id="mise-projen.SettingsStatus"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsStatus.Initializer"></a>

```typescript
import { SettingsStatus } from 'mise-projen'

const settingsStatus: SettingsStatus = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsStatus.property.depsStaleReminder">depsStaleReminder</a></code> | <code>string</code> | How often an activated shell repeats the stale `[deps]` warning until the provider is up to date. |
| <code><a href="#mise-projen.SettingsStatus.property.missingTools">missingTools</a></code> | <code><a href="#mise-projen.SettingsStatusMissingTools">SettingsStatusMissingTools</a></code> | When to warn that tools requested by config are not installed. |
| <code><a href="#mise-projen.SettingsStatus.property.showDepsStale">showDepsStale</a></code> | <code>boolean</code> | Warn in an activated shell when a `[deps]` provider with `auto = true` is out of date. |
| <code><a href="#mise-projen.SettingsStatus.property.showEnv">showEnv</a></code> | <code>boolean</code> | When you change directories in an activated shell, list the environment variables that mise adds, changes or removes. |
| <code><a href="#mise-projen.SettingsStatus.property.showEnvIgnore">showEnvIgnore</a></code> | <code>string[]</code> | Environment variable names (or glob patterns) that `status.show_env` leaves out. |
| <code><a href="#mise-projen.SettingsStatus.property.showTools">showTools</a></code> | <code>boolean</code> | When you change directories in an activated shell, list the tool versions that become active or inactive. |
| <code><a href="#mise-projen.SettingsStatus.property.truncate">truncate</a></code> | <code>boolean</code> | Cut the lines from `status.show_env` and `status.show_tools` to the terminal width. |

---

##### `depsStaleReminder`<sup>Optional</sup> <a name="depsStaleReminder" id="mise-projen.SettingsStatus.property.depsStaleReminder"></a>

```typescript
public readonly depsStaleReminder: string;
```

- *Type:* string

How often an activated shell repeats the stale `[deps]` warning until the provider is up to date.

---

##### `missingTools`<sup>Optional</sup> <a name="missingTools" id="mise-projen.SettingsStatus.property.missingTools"></a>

```typescript
public readonly missingTools: SettingsStatusMissingTools;
```

- *Type:* <a href="#mise-projen.SettingsStatusMissingTools">SettingsStatusMissingTools</a>

When to warn that tools requested by config are not installed.

---

##### `showDepsStale`<sup>Optional</sup> <a name="showDepsStale" id="mise-projen.SettingsStatus.property.showDepsStale"></a>

```typescript
public readonly showDepsStale: boolean;
```

- *Type:* boolean

Warn in an activated shell when a `[deps]` provider with `auto = true` is out of date.

---

##### `showEnv`<sup>Optional</sup> <a name="showEnv" id="mise-projen.SettingsStatus.property.showEnv"></a>

```typescript
public readonly showEnv: boolean;
```

- *Type:* boolean

When you change directories in an activated shell, list the environment variables that mise adds, changes or removes.

---

##### `showEnvIgnore`<sup>Optional</sup> <a name="showEnvIgnore" id="mise-projen.SettingsStatus.property.showEnvIgnore"></a>

```typescript
public readonly showEnvIgnore: string[];
```

- *Type:* string[]

Environment variable names (or glob patterns) that `status.show_env` leaves out.

---

##### `showTools`<sup>Optional</sup> <a name="showTools" id="mise-projen.SettingsStatus.property.showTools"></a>

```typescript
public readonly showTools: boolean;
```

- *Type:* boolean

When you change directories in an activated shell, list the tool versions that become active or inactive.

---

##### `truncate`<sup>Optional</sup> <a name="truncate" id="mise-projen.SettingsStatus.property.truncate"></a>

```typescript
public readonly truncate: boolean;
```

- *Type:* boolean

Cut the lines from `status.show_env` and `status.show_tools` to the terminal width.

---

### SettingsSwift <a name="SettingsSwift" id="mise-projen.SettingsSwift"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsSwift.Initializer"></a>

```typescript
import { SettingsSwift } from 'mise-projen'

const settingsSwift: SettingsSwift = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsSwift.property.gpgVerify">gpgVerify</a></code> | <code>boolean</code> | Verify the OpenPGP signature of Swift downloads on Linux. |
| <code><a href="#mise-projen.SettingsSwift.property.platform">platform</a></code> | <code>string</code> | Linux distribution build of Swift to download, such as `ubuntu24.04` or `fedora41`. |

---

##### `gpgVerify`<sup>Optional</sup> <a name="gpgVerify" id="mise-projen.SettingsSwift.property.gpgVerify"></a>

```typescript
public readonly gpgVerify: boolean;
```

- *Type:* boolean

Verify the OpenPGP signature of Swift downloads on Linux.

---

##### `platform`<sup>Optional</sup> <a name="platform" id="mise-projen.SettingsSwift.property.platform"></a>

```typescript
public readonly platform: string;
```

- *Type:* string

Linux distribution build of Swift to download, such as `ubuntu24.04` or `fedora41`.

---

### SettingsSystemPackages <a name="SettingsSystemPackages" id="mise-projen.SettingsSystemPackages"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsSystemPackages.Initializer"></a>

```typescript
import { SettingsSystemPackages } from 'mise-projen'

const settingsSystemPackages: SettingsSystemPackages = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsSystemPackages.property.elevateWith">elevateWith</a></code> | <code>string</code> | Command mise uses to get root instead of `sudo`, such as `run0` or `doas`. |
| <code><a href="#mise-projen.SettingsSystemPackages.property.managers">managers</a></code> | <code>string[]</code> | Package managers that mise may use for `[bootstrap.packages]` and missing plugin dependencies. |
| <code><a href="#mise-projen.SettingsSystemPackages.property.ostree">ostree</a></code> | <code><a href="#mise-projen.SettingsSystemPackagesOstree">SettingsSystemPackagesOstree</a></code> | What mise does with `dnf:` packages on an image-based Fedora host such as Silverblue or Bazzite. |
| <code><a href="#mise-projen.SettingsSystemPackages.property.pacmanFullUpgrade">pacmanFullUpgrade</a></code> | <code>boolean</code> | Upgrade the whole system with `pacman -Syu` wherever `[bootstrap.packages]` would refresh the pacman databases. |
| <code><a href="#mise-projen.SettingsSystemPackages.property.pacmanKeepFiles">pacmanKeepFiles</a></code> | <code>string[]</code> | Files of package names that `bootstrap packages prune` keeps for `pacman` and `aur`. |
| <code><a href="#mise-projen.SettingsSystemPackages.property.prefer">prefer</a></code> | <code>string[]</code> | Package managers, in order, that an unprefixed `[bootstrap.packages]` key may use. |
| <code><a href="#mise-projen.SettingsSystemPackages.property.sudo">sudo</a></code> | <code>boolean</code> | Let mise run `sudo` for steps that need root, such as system packages and `mise install --system`. |

---

##### `elevateWith`<sup>Optional</sup> <a name="elevateWith" id="mise-projen.SettingsSystemPackages.property.elevateWith"></a>

```typescript
public readonly elevateWith: string;
```

- *Type:* string

Command mise uses to get root instead of `sudo`, such as `run0` or `doas`.

---

##### `managers`<sup>Optional</sup> <a name="managers" id="mise-projen.SettingsSystemPackages.property.managers"></a>

```typescript
public readonly managers: string[];
```

- *Type:* string[]

Package managers that mise may use for `[bootstrap.packages]` and missing plugin dependencies.

---

##### `ostree`<sup>Optional</sup> <a name="ostree" id="mise-projen.SettingsSystemPackages.property.ostree"></a>

```typescript
public readonly ostree: SettingsSystemPackagesOstree;
```

- *Type:* <a href="#mise-projen.SettingsSystemPackagesOstree">SettingsSystemPackagesOstree</a>

What mise does with `dnf:` packages on an image-based Fedora host such as Silverblue or Bazzite.

---

##### `pacmanFullUpgrade`<sup>Optional</sup> <a name="pacmanFullUpgrade" id="mise-projen.SettingsSystemPackages.property.pacmanFullUpgrade"></a>

```typescript
public readonly pacmanFullUpgrade: boolean;
```

- *Type:* boolean

Upgrade the whole system with `pacman -Syu` wherever `[bootstrap.packages]` would refresh the pacman databases.

---

##### `pacmanKeepFiles`<sup>Optional</sup> <a name="pacmanKeepFiles" id="mise-projen.SettingsSystemPackages.property.pacmanKeepFiles"></a>

```typescript
public readonly pacmanKeepFiles: string[];
```

- *Type:* string[]

Files of package names that `bootstrap packages prune` keeps for `pacman` and `aur`.

---

##### `prefer`<sup>Optional</sup> <a name="prefer" id="mise-projen.SettingsSystemPackages.property.prefer"></a>

```typescript
public readonly prefer: string[];
```

- *Type:* string[]

Package managers, in order, that an unprefixed `[bootstrap.packages]` key may use.

---

##### `sudo`<sup>Optional</sup> <a name="sudo" id="mise-projen.SettingsSystemPackages.property.sudo"></a>

```typescript
public readonly sudo: boolean;
```

- *Type:* boolean

Let mise run `sudo` for steps that need root, such as system packages and `mise install --system`.

---

### SettingsTask <a name="SettingsTask" id="mise-projen.SettingsTask"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsTask.Initializer"></a>

```typescript
import { SettingsTask } from 'mise-projen'

const settingsTask: SettingsTask = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsTask.property.autoInfer">autoInfer</a></code> | <code>string[]</code> | Workspace providers whose package scripts mise imports as tasks, such as `node`. |
| <code><a href="#mise-projen.SettingsTask.property.cache">cache</a></code> | <code><a href="#mise-projen.SettingsTaskCache">SettingsTaskCache</a></code> | *No description.* |
| <code><a href="#mise-projen.SettingsTask.property.cacheDir">cacheDir</a></code> | <code>string</code> | [experimental] Directory for the task artifact cache. |
| <code><a href="#mise-projen.SettingsTask.property.cacheMaxAge">cacheMaxAge</a></code> | <code>string</code> | [experimental] Remove task artifact cache entries that have not been used for this long. |
| <code><a href="#mise-projen.SettingsTask.property.cacheMaxSize">cacheMaxSize</a></code> | <code>string</code> | [experimental] Maximum total size of the task artifact cache, such as `500MB` or `2GiB`. |
| <code><a href="#mise-projen.SettingsTask.property.cacheRemoteMode">cacheRemoteMode</a></code> | <code><a href="#mise-projen.SettingsTaskCacheRemoteMode">SettingsTaskCacheRemoteMode</a></code> | Deprecated alias for `task.cache.remote_mode`. |
| <code><a href="#mise-projen.SettingsTask.property.cacheRemoteNamespace">cacheRemoteNamespace</a></code> | <code>string</code> | Deprecated alias for `task.cache.remote_namespace`. |
| <code><a href="#mise-projen.SettingsTask.property.cacheRemoteOidcAudience">cacheRemoteOidcAudience</a></code> | <code>string</code> | Deprecated alias for `task.cache.remote_oidc_audience`. |
| <code><a href="#mise-projen.SettingsTask.property.cacheRemoteToken">cacheRemoteToken</a></code> | <code>string</code> | Deprecated alias for `task.cache.remote_token`. |
| <code><a href="#mise-projen.SettingsTask.property.cacheRemoteTokenFile">cacheRemoteTokenFile</a></code> | <code>string</code> | Deprecated alias for `task.cache.remote_token_file`. |
| <code><a href="#mise-projen.SettingsTask.property.cacheRemoteUrl">cacheRemoteUrl</a></code> | <code>string</code> | Deprecated alias for `task.cache.remote_url`. |
| <code><a href="#mise-projen.SettingsTask.property.disablePaths">disablePaths</a></code> | <code>string[]</code> | Paths that mise does not look for tasks in. |
| <code><a href="#mise-projen.SettingsTask.property.disableSpecFromRunScripts">disableSpecFromRunScripts</a></code> | <code>boolean</code> | Build task usage specs only from the `usage` field, ignoring deprecated `arg()`, `option()` and `flag()` in run scripts. |
| <code><a href="#mise-projen.SettingsTask.property.history">history</a></code> | <code>boolean</code> | Record each task run's duration and result for `mise tasks history`. |
| <code><a href="#mise-projen.SettingsTask.property.historyLimit">historyLimit</a></code> | <code>number</code> | How many recent runs of each task `mise tasks history` keeps. |
| <code><a href="#mise-projen.SettingsTask.property.lockPools">lockPools</a></code> | <code>{[ key: string ]: string}</code> | How many slots each named task `lock` has, for locks that several runs hold at once. |
| <code><a href="#mise-projen.SettingsTask.property.lockTimeout">lockTimeout</a></code> | <code>string</code> | How long a task waits for a lock another run holds before it fails. |
| <code><a href="#mise-projen.SettingsTask.property.logs">logs</a></code> | <code>boolean</code> | Keep the output of each task's last run, for `mise tasks log`. |
| <code><a href="#mise-projen.SettingsTask.property.lsGlobal">lsGlobal</a></code> | <code>boolean</code> | List global tasks in `mise tasks ls` alongside the project's tasks. |
| <code><a href="#mise-projen.SettingsTask.property.monorepoDepth">monorepoDepth</a></code> | <code>number</code> | Maximum directory depth for automatic monorepo discovery, which is deprecated. |
| <code><a href="#mise-projen.SettingsTask.property.monorepoExcludeDirs">monorepoExcludeDirs</a></code> | <code>string[]</code> | Directory names that automatic monorepo discovery skips. |
| <code><a href="#mise-projen.SettingsTask.property.monorepoRespectGitignore">monorepoRespectGitignore</a></code> | <code>boolean</code> | Skip directories that `.gitignore` files ignore during automatic monorepo discovery. |
| <code><a href="#mise-projen.SettingsTask.property.output">output</a></code> | <code><a href="#mise-projen.SettingsTaskOutput">SettingsTaskOutput</a></code> | Default output style for `mise run`. |
| <code><a href="#mise-projen.SettingsTask.property.quiet">quiet</a></code> | <code>boolean</code> | Hide mise's own messages while tasks run, without changing other mise commands. |
| <code><a href="#mise-projen.SettingsTask.property.remoteNoCache">remoteNoCache</a></code> | <code>boolean</code> | Download remote task files and task includes on every run instead of using the cached copy. |
| <code><a href="#mise-projen.SettingsTask.property.runAutoInstall">runAutoInstall</a></code> | <code>boolean</code> | Install missing tools automatically before tasks run. |
| <code><a href="#mise-projen.SettingsTask.property.showFullCmd">showFullCmd</a></code> | <code>boolean</code> | Print each task's full command line instead of truncating it to the terminal width. |
| <code><a href="#mise-projen.SettingsTask.property.skip">skip</a></code> | <code>string[]</code> | Names of tasks that `mise run` skips. |
| <code><a href="#mise-projen.SettingsTask.property.skipDepends">skipDepends</a></code> | <code>boolean</code> | Run only the tasks named on the command line, skipping their dependencies; |
| <code><a href="#mise-projen.SettingsTask.property.sourceFreshnessEqualMtimeIsFresh">sourceFreshnessEqualMtimeIsFresh</a></code> | <code>boolean</code> | Treat a task as up to date when its newest source and its outputs have the same modification time. |
| <code><a href="#mise-projen.SettingsTask.property.sourceFreshnessHashContents">sourceFreshnessHashContents</a></code> | <code>boolean</code> | Decide whether a task's sources changed by hashing their contents instead of comparing modification times. |
| <code><a href="#mise-projen.SettingsTask.property.timeout">timeout</a></code> | <code>string</code> | Time limit for a whole `mise run` invocation, across every task it runs. |
| <code><a href="#mise-projen.SettingsTask.property.timings">timings</a></code> | <code>boolean</code> | Print each task's elapsed time when it finishes. |

---

##### `autoInfer`<sup>Optional</sup> <a name="autoInfer" id="mise-projen.SettingsTask.property.autoInfer"></a>

```typescript
public readonly autoInfer: string[];
```

- *Type:* string[]

Workspace providers whose package scripts mise imports as tasks, such as `node`.

---

##### `cache`<sup>Optional</sup> <a name="cache" id="mise-projen.SettingsTask.property.cache"></a>

```typescript
public readonly cache: SettingsTaskCache;
```

- *Type:* <a href="#mise-projen.SettingsTaskCache">SettingsTaskCache</a>

---

##### `cacheDir`<sup>Optional</sup> <a name="cacheDir" id="mise-projen.SettingsTask.property.cacheDir"></a>

```typescript
public readonly cacheDir: string;
```

- *Type:* string

[experimental] Directory for the task artifact cache.

---

##### `cacheMaxAge`<sup>Optional</sup> <a name="cacheMaxAge" id="mise-projen.SettingsTask.property.cacheMaxAge"></a>

```typescript
public readonly cacheMaxAge: string;
```

- *Type:* string

[experimental] Remove task artifact cache entries that have not been used for this long.

---

##### `cacheMaxSize`<sup>Optional</sup> <a name="cacheMaxSize" id="mise-projen.SettingsTask.property.cacheMaxSize"></a>

```typescript
public readonly cacheMaxSize: string;
```

- *Type:* string

[experimental] Maximum total size of the task artifact cache, such as `500MB` or `2GiB`.

---

##### `cacheRemoteMode`<sup>Optional</sup> <a name="cacheRemoteMode" id="mise-projen.SettingsTask.property.cacheRemoteMode"></a>

```typescript
public readonly cacheRemoteMode: SettingsTaskCacheRemoteMode;
```

- *Type:* <a href="#mise-projen.SettingsTaskCacheRemoteMode">SettingsTaskCacheRemoteMode</a>

Deprecated alias for `task.cache.remote_mode`.

---

##### `cacheRemoteNamespace`<sup>Optional</sup> <a name="cacheRemoteNamespace" id="mise-projen.SettingsTask.property.cacheRemoteNamespace"></a>

```typescript
public readonly cacheRemoteNamespace: string;
```

- *Type:* string

Deprecated alias for `task.cache.remote_namespace`.

---

##### `cacheRemoteOidcAudience`<sup>Optional</sup> <a name="cacheRemoteOidcAudience" id="mise-projen.SettingsTask.property.cacheRemoteOidcAudience"></a>

```typescript
public readonly cacheRemoteOidcAudience: string;
```

- *Type:* string

Deprecated alias for `task.cache.remote_oidc_audience`.

---

##### `cacheRemoteToken`<sup>Optional</sup> <a name="cacheRemoteToken" id="mise-projen.SettingsTask.property.cacheRemoteToken"></a>

```typescript
public readonly cacheRemoteToken: string;
```

- *Type:* string

Deprecated alias for `task.cache.remote_token`.

---

##### `cacheRemoteTokenFile`<sup>Optional</sup> <a name="cacheRemoteTokenFile" id="mise-projen.SettingsTask.property.cacheRemoteTokenFile"></a>

```typescript
public readonly cacheRemoteTokenFile: string;
```

- *Type:* string

Deprecated alias for `task.cache.remote_token_file`.

---

##### `cacheRemoteUrl`<sup>Optional</sup> <a name="cacheRemoteUrl" id="mise-projen.SettingsTask.property.cacheRemoteUrl"></a>

```typescript
public readonly cacheRemoteUrl: string;
```

- *Type:* string

Deprecated alias for `task.cache.remote_url`.

---

##### `disablePaths`<sup>Optional</sup> <a name="disablePaths" id="mise-projen.SettingsTask.property.disablePaths"></a>

```typescript
public readonly disablePaths: string[];
```

- *Type:* string[]

Paths that mise does not look for tasks in.

---

##### `disableSpecFromRunScripts`<sup>Optional</sup> <a name="disableSpecFromRunScripts" id="mise-projen.SettingsTask.property.disableSpecFromRunScripts"></a>

```typescript
public readonly disableSpecFromRunScripts: boolean;
```

- *Type:* boolean

Build task usage specs only from the `usage` field, ignoring deprecated `arg()`, `option()` and `flag()` in run scripts.

---

##### `history`<sup>Optional</sup> <a name="history" id="mise-projen.SettingsTask.property.history"></a>

```typescript
public readonly history: boolean;
```

- *Type:* boolean

Record each task run's duration and result for `mise tasks history`.

---

##### `historyLimit`<sup>Optional</sup> <a name="historyLimit" id="mise-projen.SettingsTask.property.historyLimit"></a>

```typescript
public readonly historyLimit: number;
```

- *Type:* number

How many recent runs of each task `mise tasks history` keeps.

---

##### `lockPools`<sup>Optional</sup> <a name="lockPools" id="mise-projen.SettingsTask.property.lockPools"></a>

```typescript
public readonly lockPools: {[ key: string ]: string};
```

- *Type:* {[ key: string ]: string}

How many slots each named task `lock` has, for locks that several runs hold at once.

---

##### `lockTimeout`<sup>Optional</sup> <a name="lockTimeout" id="mise-projen.SettingsTask.property.lockTimeout"></a>

```typescript
public readonly lockTimeout: string;
```

- *Type:* string

How long a task waits for a lock another run holds before it fails.

---

##### `logs`<sup>Optional</sup> <a name="logs" id="mise-projen.SettingsTask.property.logs"></a>

```typescript
public readonly logs: boolean;
```

- *Type:* boolean

Keep the output of each task's last run, for `mise tasks log`.

---

##### `lsGlobal`<sup>Optional</sup> <a name="lsGlobal" id="mise-projen.SettingsTask.property.lsGlobal"></a>

```typescript
public readonly lsGlobal: boolean;
```

- *Type:* boolean

List global tasks in `mise tasks ls` alongside the project's tasks.

---

##### `monorepoDepth`<sup>Optional</sup> <a name="monorepoDepth" id="mise-projen.SettingsTask.property.monorepoDepth"></a>

```typescript
public readonly monorepoDepth: number;
```

- *Type:* number

Maximum directory depth for automatic monorepo discovery, which is deprecated.

---

##### `monorepoExcludeDirs`<sup>Optional</sup> <a name="monorepoExcludeDirs" id="mise-projen.SettingsTask.property.monorepoExcludeDirs"></a>

```typescript
public readonly monorepoExcludeDirs: string[];
```

- *Type:* string[]

Directory names that automatic monorepo discovery skips.

---

##### `monorepoRespectGitignore`<sup>Optional</sup> <a name="monorepoRespectGitignore" id="mise-projen.SettingsTask.property.monorepoRespectGitignore"></a>

```typescript
public readonly monorepoRespectGitignore: boolean;
```

- *Type:* boolean

Skip directories that `.gitignore` files ignore during automatic monorepo discovery.

---

##### `output`<sup>Optional</sup> <a name="output" id="mise-projen.SettingsTask.property.output"></a>

```typescript
public readonly output: SettingsTaskOutput;
```

- *Type:* <a href="#mise-projen.SettingsTaskOutput">SettingsTaskOutput</a>

Default output style for `mise run`.

---

##### `quiet`<sup>Optional</sup> <a name="quiet" id="mise-projen.SettingsTask.property.quiet"></a>

```typescript
public readonly quiet: boolean;
```

- *Type:* boolean

Hide mise's own messages while tasks run, without changing other mise commands.

---

##### `remoteNoCache`<sup>Optional</sup> <a name="remoteNoCache" id="mise-projen.SettingsTask.property.remoteNoCache"></a>

```typescript
public readonly remoteNoCache: boolean;
```

- *Type:* boolean

Download remote task files and task includes on every run instead of using the cached copy.

---

##### `runAutoInstall`<sup>Optional</sup> <a name="runAutoInstall" id="mise-projen.SettingsTask.property.runAutoInstall"></a>

```typescript
public readonly runAutoInstall: boolean;
```

- *Type:* boolean

Install missing tools automatically before tasks run.

---

##### `showFullCmd`<sup>Optional</sup> <a name="showFullCmd" id="mise-projen.SettingsTask.property.showFullCmd"></a>

```typescript
public readonly showFullCmd: boolean;
```

- *Type:* boolean

Print each task's full command line instead of truncating it to the terminal width.

---

##### `skip`<sup>Optional</sup> <a name="skip" id="mise-projen.SettingsTask.property.skip"></a>

```typescript
public readonly skip: string[];
```

- *Type:* string[]

Names of tasks that `mise run` skips.

---

##### `skipDepends`<sup>Optional</sup> <a name="skipDepends" id="mise-projen.SettingsTask.property.skipDepends"></a>

```typescript
public readonly skipDepends: boolean;
```

- *Type:* boolean

Run only the tasks named on the command line, skipping their dependencies;

same as `mise run --skip-deps`.

---

##### `sourceFreshnessEqualMtimeIsFresh`<sup>Optional</sup> <a name="sourceFreshnessEqualMtimeIsFresh" id="mise-projen.SettingsTask.property.sourceFreshnessEqualMtimeIsFresh"></a>

```typescript
public readonly sourceFreshnessEqualMtimeIsFresh: boolean;
```

- *Type:* boolean

Treat a task as up to date when its newest source and its outputs have the same modification time.

---

##### `sourceFreshnessHashContents`<sup>Optional</sup> <a name="sourceFreshnessHashContents" id="mise-projen.SettingsTask.property.sourceFreshnessHashContents"></a>

```typescript
public readonly sourceFreshnessHashContents: boolean;
```

- *Type:* boolean

Decide whether a task's sources changed by hashing their contents instead of comparing modification times.

---

##### `timeout`<sup>Optional</sup> <a name="timeout" id="mise-projen.SettingsTask.property.timeout"></a>

```typescript
public readonly timeout: string;
```

- *Type:* string

Time limit for a whole `mise run` invocation, across every task it runs.

---

##### `timings`<sup>Optional</sup> <a name="timings" id="mise-projen.SettingsTask.property.timings"></a>

```typescript
public readonly timings: boolean;
```

- *Type:* boolean

Print each task's elapsed time when it finishes.

---

### SettingsTaskCache <a name="SettingsTaskCache" id="mise-projen.SettingsTaskCache"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsTaskCache.Initializer"></a>

```typescript
import { SettingsTaskCache } from 'mise-projen'

const settingsTaskCache: SettingsTaskCache = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsTaskCache.property.auditReport">auditReport</a></code> | <code>string</code> | [experimental] File that receives every undeclared path found by the `cache.audit` task option. |
| <code><a href="#mise-projen.SettingsTaskCache.property.remoteMode">remoteMode</a></code> | <code><a href="#mise-projen.SettingsTaskCacheRemoteMode">SettingsTaskCacheRemoteMode</a></code> | [experimental] How mise uses the remote task cache server. |
| <code><a href="#mise-projen.SettingsTaskCache.property.remoteNamespace">remoteNamespace</a></code> | <code>string</code> | [experimental] Namespace that keeps this project's entries apart on the remote task cache server. |
| <code><a href="#mise-projen.SettingsTaskCache.property.remoteOidcAudience">remoteOidcAudience</a></code> | <code>string</code> | [experimental] Audience of the GitHub Actions OIDC token that mise requests for the remote task cache. |
| <code><a href="#mise-projen.SettingsTaskCache.property.remoteToken">remoteToken</a></code> | <code>string</code> | [experimental] Bearer token that mise sends to the remote task cache server. |
| <code><a href="#mise-projen.SettingsTaskCache.property.remoteTokenFile">remoteTokenFile</a></code> | <code>string</code> | [experimental] File that mise reads the remote task cache token from before each request. |
| <code><a href="#mise-projen.SettingsTaskCache.property.remoteUrl">remoteUrl</a></code> | <code>string</code> | [experimental] Base URL of the remote task cache server. |
| <code><a href="#mise-projen.SettingsTaskCache.property.statsReport">statsReport</a></code> | <code>string</code> | [deprecated] Has no effect since the built-in action cache was removed. |

---

##### `auditReport`<sup>Optional</sup> <a name="auditReport" id="mise-projen.SettingsTaskCache.property.auditReport"></a>

```typescript
public readonly auditReport: string;
```

- *Type:* string

[experimental] File that receives every undeclared path found by the `cache.audit` task option.

---

##### `remoteMode`<sup>Optional</sup> <a name="remoteMode" id="mise-projen.SettingsTaskCache.property.remoteMode"></a>

```typescript
public readonly remoteMode: SettingsTaskCacheRemoteMode;
```

- *Type:* <a href="#mise-projen.SettingsTaskCacheRemoteMode">SettingsTaskCacheRemoteMode</a>

[experimental] How mise uses the remote task cache server.

---

##### `remoteNamespace`<sup>Optional</sup> <a name="remoteNamespace" id="mise-projen.SettingsTaskCache.property.remoteNamespace"></a>

```typescript
public readonly remoteNamespace: string;
```

- *Type:* string

[experimental] Namespace that keeps this project's entries apart on the remote task cache server.

---

##### `remoteOidcAudience`<sup>Optional</sup> <a name="remoteOidcAudience" id="mise-projen.SettingsTaskCache.property.remoteOidcAudience"></a>

```typescript
public readonly remoteOidcAudience: string;
```

- *Type:* string

[experimental] Audience of the GitHub Actions OIDC token that mise requests for the remote task cache.

---

##### `remoteToken`<sup>Optional</sup> <a name="remoteToken" id="mise-projen.SettingsTaskCache.property.remoteToken"></a>

```typescript
public readonly remoteToken: string;
```

- *Type:* string

[experimental] Bearer token that mise sends to the remote task cache server.

---

##### `remoteTokenFile`<sup>Optional</sup> <a name="remoteTokenFile" id="mise-projen.SettingsTaskCache.property.remoteTokenFile"></a>

```typescript
public readonly remoteTokenFile: string;
```

- *Type:* string

[experimental] File that mise reads the remote task cache token from before each request.

---

##### `remoteUrl`<sup>Optional</sup> <a name="remoteUrl" id="mise-projen.SettingsTaskCache.property.remoteUrl"></a>

```typescript
public readonly remoteUrl: string;
```

- *Type:* string

[experimental] Base URL of the remote task cache server.

---

##### `statsReport`<sup>Optional</sup> <a name="statsReport" id="mise-projen.SettingsTaskCache.property.statsReport"></a>

```typescript
public readonly statsReport: string;
```

- *Type:* string

[deprecated] Has no effect since the built-in action cache was removed.

---

### SettingsToolUpdate <a name="SettingsToolUpdate" id="mise-projen.SettingsToolUpdate"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsToolUpdate.Initializer"></a>

```typescript
import { SettingsToolUpdate } from 'mise-projen'

const settingsToolUpdate: SettingsToolUpdate = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsToolUpdate.property.checkDuration">checkDuration</a></code> | <code>string</code> | How often mise checks for a newer version of a global tool that sets `auto_update = true`, or of every global tool with `tool_update.global_auto = true`. |
| <code><a href="#mise-projen.SettingsToolUpdate.property.globalAuto">globalAuto</a></code> | <code><a href="#mise-projen.SettingsToolUpdateGlobalAuto">SettingsToolUpdateGlobalAuto</a></code> | Update every tool in global config automatically, as if each set `auto_update` to this value. |
| <code><a href="#mise-projen.SettingsToolUpdate.property.selfUpdateFirst">selfUpdateFirst</a></code> | <code>boolean</code> | Update mise before automatic tool updates, and skip the tools if that fails. |

---

##### `checkDuration`<sup>Optional</sup> <a name="checkDuration" id="mise-projen.SettingsToolUpdate.property.checkDuration"></a>

```typescript
public readonly checkDuration: string;
```

- *Type:* string

How often mise checks for a newer version of a global tool that sets `auto_update = true`, or of every global tool with `tool_update.global_auto = true`.

---

##### `globalAuto`<sup>Optional</sup> <a name="globalAuto" id="mise-projen.SettingsToolUpdate.property.globalAuto"></a>

```typescript
public readonly globalAuto: SettingsToolUpdateGlobalAuto;
```

- *Type:* <a href="#mise-projen.SettingsToolUpdateGlobalAuto">SettingsToolUpdateGlobalAuto</a>

Update every tool in global config automatically, as if each set `auto_update` to this value.

---

##### `selfUpdateFirst`<sup>Optional</sup> <a name="selfUpdateFirst" id="mise-projen.SettingsToolUpdate.property.selfUpdateFirst"></a>

```typescript
public readonly selfUpdateFirst: boolean;
```

- *Type:* boolean

Update mise before automatic tool updates, and skip the tools if that fails.

---

### SettingsUpgrade <a name="SettingsUpgrade" id="mise-projen.SettingsUpgrade"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsUpgrade.Initializer"></a>

```typescript
import { SettingsUpgrade } from 'mise-projen'

const settingsUpgrade: SettingsUpgrade = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsUpgrade.property.autoPrune">autoPrune</a></code> | <code>boolean</code> | Remove the version that `mise upgrade` replaced once `upgrade.prune_after` has passed. |
| <code><a href="#mise-projen.SettingsUpgrade.property.prForge">prForge</a></code> | <code><a href="#mise-projen.SettingsUpgradePrForge">SettingsUpgradePrForge</a></code> | [experimental] Kind of server that `mise upgrade --pr` opens pull requests on, when it is a self-hosted one. |
| <code><a href="#mise-projen.SettingsUpgrade.property.pruneAfter">pruneAfter</a></code> | <code>string</code> | Grace period before mise removes a version that `mise upgrade` replaced. |

---

##### `autoPrune`<sup>Optional</sup> <a name="autoPrune" id="mise-projen.SettingsUpgrade.property.autoPrune"></a>

```typescript
public readonly autoPrune: boolean;
```

- *Type:* boolean

Remove the version that `mise upgrade` replaced once `upgrade.prune_after` has passed.

---

##### `prForge`<sup>Optional</sup> <a name="prForge" id="mise-projen.SettingsUpgrade.property.prForge"></a>

```typescript
public readonly prForge: SettingsUpgradePrForge;
```

- *Type:* <a href="#mise-projen.SettingsUpgradePrForge">SettingsUpgradePrForge</a>

[experimental] Kind of server that `mise upgrade --pr` opens pull requests on, when it is a self-hosted one.

---

##### `pruneAfter`<sup>Optional</sup> <a name="pruneAfter" id="mise-projen.SettingsUpgrade.property.pruneAfter"></a>

```typescript
public readonly pruneAfter: string;
```

- *Type:* string

Grace period before mise removes a version that `mise upgrade` replaced.

---

### SettingsWriteTargets <a name="SettingsWriteTargets" id="mise-projen.SettingsWriteTargets"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsWriteTargets.Initializer"></a>

```typescript
import { SettingsWriteTargets } from 'mise-projen'

const settingsWriteTargets: SettingsWriteTargets = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsWriteTargets.property.dotfiles">dotfiles</a></code> | <code>string</code> | Global config file where `mise dot add` and `mise dot track` create new `[dotfiles]` entries. |
| <code><a href="#mise-projen.SettingsWriteTargets.property.packages">packages</a></code> | <code>string</code> | Global config file where `--global` package commands create new `[bootstrap.packages]` entries. |
| <code><a href="#mise-projen.SettingsWriteTargets.property.tools">tools</a></code> | <code>string</code> | Global config file where `mise use --global` creates new `[tools]` entries. |

---

##### `dotfiles`<sup>Optional</sup> <a name="dotfiles" id="mise-projen.SettingsWriteTargets.property.dotfiles"></a>

```typescript
public readonly dotfiles: string;
```

- *Type:* string

Global config file where `mise dot add` and `mise dot track` create new `[dotfiles]` entries.

---

##### `packages`<sup>Optional</sup> <a name="packages" id="mise-projen.SettingsWriteTargets.property.packages"></a>

```typescript
public readonly packages: string;
```

- *Type:* string

Global config file where `--global` package commands create new `[bootstrap.packages]` entries.

---

##### `tools`<sup>Optional</sup> <a name="tools" id="mise-projen.SettingsWriteTargets.property.tools"></a>

```typescript
public readonly tools: string;
```

- *Type:* string

Global config file where `mise use --global` creates new `[tools]` entries.

---

### SettingsZig <a name="SettingsZig" id="mise-projen.SettingsZig"></a>

#### Initializer <a name="Initializer" id="mise-projen.SettingsZig.Initializer"></a>

```typescript
import { SettingsZig } from 'mise-projen'

const settingsZig: SettingsZig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsZig.property.useCommunityMirrors">useCommunityMirrors</a></code> | <code>boolean</code> | Download Zig from the community mirrors that ziglang.org recommends before trying ziglang.org itself. |

---

##### `useCommunityMirrors`<sup>Optional</sup> <a name="useCommunityMirrors" id="mise-projen.SettingsZig.property.useCommunityMirrors"></a>

```typescript
public readonly useCommunityMirrors: boolean;
```

- *Type:* boolean

Download Zig from the community mirrors that ziglang.org recommends before trying ziglang.org itself.

---

### TaskConfig <a name="TaskConfig" id="mise-projen.TaskConfig"></a>

configuration for task execution/management.

#### Initializer <a name="Initializer" id="mise-projen.TaskConfig.Initializer"></a>

```typescript
import { TaskConfig } from 'mise-projen'

const taskConfig: TaskConfig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.TaskConfig.property.cache">cache</a></code> | <code><a href="#mise-projen.TaskConfigCache">TaskConfigCache</a></code> | [experimental] default local artifact cache configuration for eligible tasks with sources and explicit outputs. |
| <code><a href="#mise-projen.TaskConfig.property.cascade">cascade</a></code> | <code>boolean</code> | cascade task configuration to descendant config roots. |
| <code><a href="#mise-projen.TaskConfig.property.dir">dir</a></code> | <code>string</code> | default directory to run tasks in defined in this file. |
| <code><a href="#mise-projen.TaskConfig.property.excludes">excludes</a></code> | <code>string[]</code> | config-root-relative paths or glob patterns to exclude from file-task discovery. |
| <code><a href="#mise-projen.TaskConfig.property.globalEnv">globalEnv</a></code> | <code>string[]</code> | [experimental] ambient environment variable names added to every enabled task cache key in this config scope. |
| <code><a href="#mise-projen.TaskConfig.property.globalInputs">globalInputs</a></code> | <code>string[]</code> | [experimental] config-root-relative source patterns added to every task in this config scope; |
| <code><a href="#mise-projen.TaskConfig.property.globalPassThroughEnv">globalPassThroughEnv</a></code> | <code>string[]</code> | [experimental] ambient environment variable names preserved under environment denial without affecting task cache keys. |
| <code><a href="#mise-projen.TaskConfig.property.includes">includes</a></code> | <code>string[]</code> | files/directories to include searching for tasks. |
| <code><a href="#mise-projen.TaskConfig.property.inputGroups">inputGroups</a></code> | <code>{[ key: string ]: string[]}</code> | [experimental] reusable config-root-relative source groups referenced with. |
| <code><a href="#mise-projen.TaskConfig.property.projectToolsOnly">projectToolsOnly</a></code> | <code>boolean</code> | give tasks only the tools that project config and the task declare, leaving out those declared only in global or system config. |
| <code><a href="#mise-projen.TaskConfig.property.rustCache">rustCache</a></code> | <code>any</code> | deprecated no-op; |
| <code><a href="#mise-projen.TaskConfig.property.shell">shell</a></code> | <code>string</code> | default shell to run tasks with in this config scope, or "mise" for the built-in shell. |

---

##### `cache`<sup>Optional</sup> <a name="cache" id="mise-projen.TaskConfig.property.cache"></a>

```typescript
public readonly cache: TaskConfigCache;
```

- *Type:* <a href="#mise-projen.TaskConfigCache">TaskConfigCache</a>

[experimental] default local artifact cache configuration for eligible tasks with sources and explicit outputs.

---

##### `cascade`<sup>Optional</sup> <a name="cascade" id="mise-projen.TaskConfig.property.cascade"></a>

```typescript
public readonly cascade: boolean;
```

- *Type:* boolean

cascade task configuration to descendant config roots.

---

##### `dir`<sup>Optional</sup> <a name="dir" id="mise-projen.TaskConfig.property.dir"></a>

```typescript
public readonly dir: string;
```

- *Type:* string

default directory to run tasks in defined in this file.

---

##### `excludes`<sup>Optional</sup> <a name="excludes" id="mise-projen.TaskConfig.property.excludes"></a>

```typescript
public readonly excludes: string[];
```

- *Type:* string[]

config-root-relative paths or glob patterns to exclude from file-task discovery.

---

##### `globalEnv`<sup>Optional</sup> <a name="globalEnv" id="mise-projen.TaskConfig.property.globalEnv"></a>

```typescript
public readonly globalEnv: string[];
```

- *Type:* string[]

[experimental] ambient environment variable names added to every enabled task cache key in this config scope.

---

##### `globalInputs`<sup>Optional</sup> <a name="globalInputs" id="mise-projen.TaskConfig.property.globalInputs"></a>

```typescript
public readonly globalInputs: string[];
```

- *Type:* string[]

[experimental] config-root-relative source patterns added to every task in this config scope;

entries may reference input groups with

---

##### `globalPassThroughEnv`<sup>Optional</sup> <a name="globalPassThroughEnv" id="mise-projen.TaskConfig.property.globalPassThroughEnv"></a>

```typescript
public readonly globalPassThroughEnv: string[];
```

- *Type:* string[]

[experimental] ambient environment variable names preserved under environment denial without affecting task cache keys.

---

##### `includes`<sup>Optional</sup> <a name="includes" id="mise-projen.TaskConfig.property.includes"></a>

```typescript
public readonly includes: string[];
```

- *Type:* string[]

files/directories to include searching for tasks.

Can be local paths, git repository URLs using git:: prefix (e.g., git::https://github.com/org/repo.git//path?ref=branch), OCI artifacts using oci:: prefix (e.g., oci::ghcr.io/org/tasks:1.0.0), or zip archives using zip:: prefix (e.g., zip::https://example.com/tasks.zip)

---

##### `inputGroups`<sup>Optional</sup> <a name="inputGroups" id="mise-projen.TaskConfig.property.inputGroups"></a>

```typescript
public readonly inputGroups: {[ key: string ]: string[]};
```

- *Type:* {[ key: string ]: string[]}

[experimental] reusable config-root-relative source groups referenced with.

---

##### `projectToolsOnly`<sup>Optional</sup> <a name="projectToolsOnly" id="mise-projen.TaskConfig.property.projectToolsOnly"></a>

```typescript
public readonly projectToolsOnly: boolean;
```

- *Type:* boolean

give tasks only the tools that project config and the task declare, leaving out those declared only in global or system config.

---

##### `rustCache`<sup>Optional</sup> <a name="rustCache" id="mise-projen.TaskConfig.property.rustCache"></a>

```typescript
public readonly rustCache: any;
```

- *Type:* any

deprecated no-op;

use mbx for Rust action caching instead: https://mr-boxington.jdx.dev/getting-started

---

##### `shell`<sup>Optional</sup> <a name="shell" id="mise-projen.TaskConfig.property.shell"></a>

```typescript
public readonly shell: string;
```

- *Type:* string

default shell to run tasks with in this config scope, or "mise" for the built-in shell.

---

### TaskConfigCache <a name="TaskConfigCache" id="mise-projen.TaskConfigCache"></a>

[experimental] default local artifact cache configuration for eligible tasks with sources and explicit outputs.

#### Initializer <a name="Initializer" id="mise-projen.TaskConfigCache.Initializer"></a>

```typescript
import { TaskConfigCache } from 'mise-projen'

const taskConfigCache: TaskConfigCache = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.TaskConfigCache.property.audit">audit</a></code> | <code>boolean</code> | report project files read or written outside declared cache sources and outputs. |
| <code><a href="#mise-projen.TaskConfigCache.property.commandInputs">commandInputs</a></code> | <code>string[]</code> | commands whose stdout and stderr affect eligible task cache keys. |
| <code><a href="#mise-projen.TaskConfigCache.property.enabled">enabled</a></code> | <code>boolean</code> | store and restore eligible task outputs from the local mise cache. |
| <code><a href="#mise-projen.TaskConfigCache.property.env">env</a></code> | <code>string[]</code> | ambient environment variable names whose values affect eligible task cache keys. |
| <code><a href="#mise-projen.TaskConfigCache.property.sandbox">sandbox</a></code> | <code>boolean</code> | run eligible tasks in a sandbox that allows reading their sources and writing their outputs, and blocks the network and undeclared environment variables (enforced on Linux). |

---

##### `audit`<sup>Optional</sup> <a name="audit" id="mise-projen.TaskConfigCache.property.audit"></a>

```typescript
public readonly audit: boolean;
```

- *Type:* boolean

report project files read or written outside declared cache sources and outputs.

Needs Linux and strace: elsewhere mise warns and runs the task without auditing. A task that is raw or interactive, or that receives secrets, is not audited either

---

##### `commandInputs`<sup>Optional</sup> <a name="commandInputs" id="mise-projen.TaskConfigCache.property.commandInputs"></a>

```typescript
public readonly commandInputs: string[];
```

- *Type:* string[]

commands whose stdout and stderr affect eligible task cache keys.

---

##### `enabled`<sup>Optional</sup> <a name="enabled" id="mise-projen.TaskConfigCache.property.enabled"></a>

```typescript
public readonly enabled: boolean;
```

- *Type:* boolean

store and restore eligible task outputs from the local mise cache.

---

##### `env`<sup>Optional</sup> <a name="env" id="mise-projen.TaskConfigCache.property.env"></a>

```typescript
public readonly env: string[];
```

- *Type:* string[]

ambient environment variable names whose values affect eligible task cache keys.

---

##### `sandbox`<sup>Optional</sup> <a name="sandbox" id="mise-projen.TaskConfigCache.property.sandbox"></a>

```typescript
public readonly sandbox: boolean;
```

- *Type:* boolean

run eligible tasks in a sandbox that allows reading their sources and writing their outputs, and blocks the network and undeclared environment variables (enforced on Linux).

---

### ToolConfig <a name="ToolConfig" id="mise-projen.ToolConfig"></a>

policy for tools declared by configs sharing the containing config root.

#### Initializer <a name="Initializer" id="mise-projen.ToolConfig.Initializer"></a>

```typescript
import { ToolConfig } from 'mise-projen'

const toolConfig: ToolConfig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.ToolConfig.property.locked">locked</a></code> | <code>boolean</code> | require tools declared by this config root to resolve and install from their lockfiles. |

---

##### `locked`<sup>Optional</sup> <a name="locked" id="mise-projen.ToolConfig.property.locked"></a>

```typescript
public readonly locked: boolean;
```

- *Type:* boolean

require tools declared by this config root to resolve and install from their lockfiles.

---

### Vars <a name="Vars" id="mise-projen.Vars"></a>

variables to set.

#### Initializer <a name="Initializer" id="mise-projen.Vars.Initializer"></a>

```typescript
import { Vars } from 'mise-projen'

const vars: Vars = { ... }
```


## Classes <a name="Classes" id="Classes"></a>

### BootstrapRemoteInstallMise <a name="BootstrapRemoteInstallMise" id="mise-projen.BootstrapRemoteInstallMise"></a>


#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.BootstrapRemoteInstallMise.fromBoolean">fromBoolean</a></code> | *No description.* |
| <code><a href="#mise-projen.BootstrapRemoteInstallMise.fromString">fromString</a></code> | *No description.* |

---

##### `fromBoolean` <a name="fromBoolean" id="mise-projen.BootstrapRemoteInstallMise.fromBoolean"></a>

```typescript
import { BootstrapRemoteInstallMise } from 'mise-projen'

BootstrapRemoteInstallMise.fromBoolean(value: boolean)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.BootstrapRemoteInstallMise.fromBoolean.parameter.value"></a>

- *Type:* boolean

---

##### `fromString` <a name="fromString" id="mise-projen.BootstrapRemoteInstallMise.fromString"></a>

```typescript
import { BootstrapRemoteInstallMise } from 'mise-projen'

BootstrapRemoteInstallMise.fromString(value: string)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.BootstrapRemoteInstallMise.fromString.parameter.value"></a>

- *Type:* string

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.BootstrapRemoteInstallMise.property.value">value</a></code> | <code>boolean \| string</code> | *No description.* |

---

##### `value`<sup>Required</sup> <a name="value" id="mise-projen.BootstrapRemoteInstallMise.property.value"></a>

```typescript
public readonly value: boolean | string;
```

- *Type:* boolean | string

---


### Mise <a name="Mise" id="mise-projen.Mise"></a>

- *Implements:* constructs.IMixin

A mixin that adds mise (https://mise.jdx.dev) support to any projen project.

Apply it with `project.with(new Mise(options))` (or `applyTo()` directly).
Applying multiple `Mise` mixins to the same project merges their
configuration into a single `mise.toml`, backed by `MiseFile`.

*Example*

```typescript
project.with(new Mise({ config: { tools: { node: ['24'] } } }));
```


#### Initializers <a name="Initializers" id="mise-projen.Mise.Initializer"></a>

```typescript
import { Mise } from 'mise-projen'

new Mise(options?: MiseOptions)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.Mise.Initializer.parameter.options">options</a></code> | <code><a href="#mise-projen.MiseOptions">MiseOptions</a></code> | *No description.* |

---

##### `options`<sup>Optional</sup> <a name="options" id="mise-projen.Mise.Initializer.parameter.options"></a>

- *Type:* <a href="#mise-projen.MiseOptions">MiseOptions</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.Mise.addTools">addTools</a></code> | Adds (or extends) dev tools managed by mise. |
| <code><a href="#mise-projen.Mise.applyTo">applyTo</a></code> | Ensures a `MiseFile` exists on the project and merges this mixin's configuration into it. |
| <code><a href="#mise-projen.Mise.discoverTools">discoverTools</a></code> | Discovers and adds tools to the mixin's configuration based on the project's setup. |
| <code><a href="#mise-projen.Mise.merge">merge</a></code> | Deep-merges the given configuration fragment into this mixin's configuration. |
| <code><a href="#mise-projen.Mise.supports">supports</a></code> | Returns true if the construct is a projen `Project`. |

---

##### `addTools` <a name="addTools" id="mise-projen.Mise.addTools"></a>

```typescript
public addTools(tools: {[ key: string ]: string | string[]}): void
```

Adds (or extends) dev tools managed by mise.

*Example*

```typescript
mise.addTools({ node: '24', pnpm: ['11', '10'] });
```


###### `tools`<sup>Required</sup> <a name="tools" id="mise-projen.Mise.addTools.parameter.tools"></a>

- *Type:* {[ key: string ]: string | string[]}

---

##### `applyTo` <a name="applyTo" id="mise-projen.Mise.applyTo"></a>

```typescript
public applyTo(construct: IConstruct): void
```

Ensures a `MiseFile` exists on the project and merges this mixin's configuration into it.

###### `construct`<sup>Required</sup> <a name="construct" id="mise-projen.Mise.applyTo.parameter.construct"></a>

- *Type:* constructs.IConstruct

---

##### `discoverTools` <a name="discoverTools" id="mise-projen.Mise.discoverTools"></a>

```typescript
public discoverTools(project: Project): void
```

Discovers and adds tools to the mixin's configuration based on the project's setup.

Currently only works for projects that have node package

###### `project`<sup>Required</sup> <a name="project" id="mise-projen.Mise.discoverTools.parameter.project"></a>

- *Type:* projen.Project

The projen project instance to discover tools in.

---

##### `merge` <a name="merge" id="mise-projen.Mise.merge"></a>

```typescript
public merge(config: MiseTomlSchema): void
```

Deep-merges the given configuration fragment into this mixin's configuration.

Objects are merged key by key, arrays are concatenated and de-duplicated, and
any other value overwrites the previous one.

###### `config`<sup>Required</sup> <a name="config" id="mise-projen.Mise.merge.parameter.config"></a>

- *Type:* <a href="#mise-projen.MiseTomlSchema">MiseTomlSchema</a>

---

##### `supports` <a name="supports" id="mise-projen.Mise.supports"></a>

```typescript
public supports(construct: IConstruct): boolean
```

Returns true if the construct is a projen `Project`.

###### `construct`<sup>Required</sup> <a name="construct" id="mise-projen.Mise.supports.parameter.construct"></a>

- *Type:* constructs.IConstruct

---




### MiseTomlSchemaBootstrapLinuxFirewallRulesPort <a name="MiseTomlSchemaBootstrapLinuxFirewallRulesPort" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesPort"></a>

single port number or inclusive range.


#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesPort.fromNumber">fromNumber</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesPort.fromString">fromString</a></code> | *No description.* |

---

##### `fromNumber` <a name="fromNumber" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesPort.fromNumber"></a>

```typescript
import { MiseTomlSchemaBootstrapLinuxFirewallRulesPort } from 'mise-projen'

MiseTomlSchemaBootstrapLinuxFirewallRulesPort.fromNumber(value: number)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesPort.fromNumber.parameter.value"></a>

- *Type:* number

---

##### `fromString` <a name="fromString" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesPort.fromString"></a>

```typescript
import { MiseTomlSchemaBootstrapLinuxFirewallRulesPort } from 'mise-projen'

MiseTomlSchemaBootstrapLinuxFirewallRulesPort.fromString(value: string)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesPort.fromString.parameter.value"></a>

- *Type:* string

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesPort.property.value">value</a></code> | <code>number \| string</code> | *No description.* |

---

##### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesPort.property.value"></a>

```typescript
public readonly value: number | string;
```

- *Type:* number | string

---


### MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin <a name="MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin"></a>

the user macOS logs in automatically at boot: a user name, true for the user running bootstrap, or false for none;

a user also needs /etc/kcpassword, which macOS writes when the password is entered in System Settings


#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin.fromBoolean">fromBoolean</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin.fromString">fromString</a></code> | *No description.* |

---

##### `fromBoolean` <a name="fromBoolean" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin.fromBoolean"></a>

```typescript
import { MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin } from 'mise-projen'

MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin.fromBoolean(value: boolean)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin.fromBoolean.parameter.value"></a>

- *Type:* boolean

---

##### `fromString` <a name="fromString" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin.fromString"></a>

```typescript
import { MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin } from 'mise-projen'

MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin.fromString(value: string)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin.fromString.parameter.value"></a>

- *Type:* string

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin.property.value">value</a></code> | <code>boolean \| string</code> | *No description.* |

---

##### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosExpectAutoLogin.property.value"></a>

```typescript
public readonly value: boolean | string;
```

- *Type:* boolean | string

---


### MiseTomlSchemaBootstrapSettingsMacosPower <a name="MiseTomlSchemaBootstrapSettingsMacosPower" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosPower"></a>

a pmset value: minutes or a number for sleep timers, or a boolean for an on/off setting, which mise writes as 1 or 0.


#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosPower.fromBoolean">fromBoolean</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosPower.fromNumber">fromNumber</a></code> | *No description.* |

---

##### `fromBoolean` <a name="fromBoolean" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosPower.fromBoolean"></a>

```typescript
import { MiseTomlSchemaBootstrapSettingsMacosPower } from 'mise-projen'

MiseTomlSchemaBootstrapSettingsMacosPower.fromBoolean(value: boolean)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosPower.fromBoolean.parameter.value"></a>

- *Type:* boolean

---

##### `fromNumber` <a name="fromNumber" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosPower.fromNumber"></a>

```typescript
import { MiseTomlSchemaBootstrapSettingsMacosPower } from 'mise-projen'

MiseTomlSchemaBootstrapSettingsMacosPower.fromNumber(value: number)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosPower.fromNumber.parameter.value"></a>

- *Type:* number

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosPower.property.value">value</a></code> | <code>boolean \| number</code> | *No description.* |

---

##### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosPower.property.value"></a>

```typescript
public readonly value: boolean | number;
```

- *Type:* boolean | number

---


### MiseTomlSchemaBootstrapWindowsFirewallRulesPort <a name="MiseTomlSchemaBootstrapWindowsFirewallRulesPort" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesPort"></a>

single port number or inclusive range at the destination of the traffic;

needs protocol


#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesPort.fromNumber">fromNumber</a></code> | *No description.* |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesPort.fromString">fromString</a></code> | *No description.* |

---

##### `fromNumber` <a name="fromNumber" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesPort.fromNumber"></a>

```typescript
import { MiseTomlSchemaBootstrapWindowsFirewallRulesPort } from 'mise-projen'

MiseTomlSchemaBootstrapWindowsFirewallRulesPort.fromNumber(value: number)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesPort.fromNumber.parameter.value"></a>

- *Type:* number

---

##### `fromString` <a name="fromString" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesPort.fromString"></a>

```typescript
import { MiseTomlSchemaBootstrapWindowsFirewallRulesPort } from 'mise-projen'

MiseTomlSchemaBootstrapWindowsFirewallRulesPort.fromString(value: string)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesPort.fromString.parameter.value"></a>

- *Type:* string

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesPort.property.value">value</a></code> | <code>number \| string</code> | *No description.* |

---

##### `value`<sup>Required</sup> <a name="value" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesPort.property.value"></a>

```typescript
public readonly value: number | string;
```

- *Type:* number | string

---


### SettingsPythonUvVenvAuto <a name="SettingsPythonUvVenvAuto" id="mise-projen.SettingsPythonUvVenvAuto"></a>

Activate, and optionally create, the virtualenv of the uv project around the current directory.


#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsPythonUvVenvAuto.fromBoolean">fromBoolean</a></code> | *No description.* |
| <code><a href="#mise-projen.SettingsPythonUvVenvAuto.fromString">fromString</a></code> | *No description.* |

---

##### `fromBoolean` <a name="fromBoolean" id="mise-projen.SettingsPythonUvVenvAuto.fromBoolean"></a>

```typescript
import { SettingsPythonUvVenvAuto } from 'mise-projen'

SettingsPythonUvVenvAuto.fromBoolean(value: boolean)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.SettingsPythonUvVenvAuto.fromBoolean.parameter.value"></a>

- *Type:* boolean

---

##### `fromString` <a name="fromString" id="mise-projen.SettingsPythonUvVenvAuto.fromString"></a>

```typescript
import { SettingsPythonUvVenvAuto } from 'mise-projen'

SettingsPythonUvVenvAuto.fromString(value: string)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.SettingsPythonUvVenvAuto.fromString.parameter.value"></a>

- *Type:* string

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsPythonUvVenvAuto.property.value">value</a></code> | <code>boolean \| string</code> | *No description.* |

---

##### `value`<sup>Required</sup> <a name="value" id="mise-projen.SettingsPythonUvVenvAuto.property.value"></a>

```typescript
public readonly value: boolean | string;
```

- *Type:* boolean | string

---


### SettingsSelfUpdateAuto <a name="SettingsSelfUpdateAuto" id="mise-projen.SettingsSelfUpdateAuto"></a>

Update mise automatically before running eligible commands.


#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsSelfUpdateAuto.fromBoolean">fromBoolean</a></code> | *No description.* |
| <code><a href="#mise-projen.SettingsSelfUpdateAuto.fromString">fromString</a></code> | *No description.* |

---

##### `fromBoolean` <a name="fromBoolean" id="mise-projen.SettingsSelfUpdateAuto.fromBoolean"></a>

```typescript
import { SettingsSelfUpdateAuto } from 'mise-projen'

SettingsSelfUpdateAuto.fromBoolean(value: boolean)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.SettingsSelfUpdateAuto.fromBoolean.parameter.value"></a>

- *Type:* boolean

---

##### `fromString` <a name="fromString" id="mise-projen.SettingsSelfUpdateAuto.fromString"></a>

```typescript
import { SettingsSelfUpdateAuto } from 'mise-projen'

SettingsSelfUpdateAuto.fromString(value: string)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.SettingsSelfUpdateAuto.fromString.parameter.value"></a>

- *Type:* string

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsSelfUpdateAuto.property.value">value</a></code> | <code>boolean \| string</code> | *No description.* |

---

##### `value`<sup>Required</sup> <a name="value" id="mise-projen.SettingsSelfUpdateAuto.property.value"></a>

```typescript
public readonly value: boolean | string;
```

- *Type:* boolean | string

---


### SettingsToolUpdateGlobalAuto <a name="SettingsToolUpdateGlobalAuto" id="mise-projen.SettingsToolUpdateGlobalAuto"></a>

Update every tool in global config automatically, as if each set `auto_update` to this value.


#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsToolUpdateGlobalAuto.fromBoolean">fromBoolean</a></code> | *No description.* |
| <code><a href="#mise-projen.SettingsToolUpdateGlobalAuto.fromString">fromString</a></code> | *No description.* |

---

##### `fromBoolean` <a name="fromBoolean" id="mise-projen.SettingsToolUpdateGlobalAuto.fromBoolean"></a>

```typescript
import { SettingsToolUpdateGlobalAuto } from 'mise-projen'

SettingsToolUpdateGlobalAuto.fromBoolean(value: boolean)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.SettingsToolUpdateGlobalAuto.fromBoolean.parameter.value"></a>

- *Type:* boolean

---

##### `fromString` <a name="fromString" id="mise-projen.SettingsToolUpdateGlobalAuto.fromString"></a>

```typescript
import { SettingsToolUpdateGlobalAuto } from 'mise-projen'

SettingsToolUpdateGlobalAuto.fromString(value: string)
```

###### `value`<sup>Required</sup> <a name="value" id="mise-projen.SettingsToolUpdateGlobalAuto.fromString.parameter.value"></a>

- *Type:* string

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#mise-projen.SettingsToolUpdateGlobalAuto.property.value">value</a></code> | <code>boolean \| string</code> | *No description.* |

---

##### `value`<sup>Required</sup> <a name="value" id="mise-projen.SettingsToolUpdateGlobalAuto.property.value"></a>

```typescript
public readonly value: boolean | string;
```

- *Type:* boolean | string

---



## Enums <a name="Enums" id="Enums"></a>

### BootstrapAptSourcesState <a name="BootstrapAptSourcesState" id="mise-projen.BootstrapAptSourcesState"></a>

present (the default) or absent;

absent removes the source file mise wrote for this entry, and a deleted entry leaves it in place

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.BootstrapAptSourcesState.PRESENT">PRESENT</a></code> | present. |
| <code><a href="#mise-projen.BootstrapAptSourcesState.ABSENT">ABSENT</a></code> | absent. |

---

##### `PRESENT` <a name="PRESENT" id="mise-projen.BootstrapAptSourcesState.PRESENT"></a>

present.

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.BootstrapAptSourcesState.ABSENT"></a>

absent.

---


### BootstrapFilePhase <a name="BootstrapFilePhase" id="mise-projen.BootstrapFilePhase"></a>

When to apply the managed path during bootstrap;

pre-packages runs before the pre-packages hook

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.BootstrapFilePhase.PRE_HYPHEN_PACKAGES">PRE_HYPHEN_PACKAGES</a></code> | pre-packages. |
| <code><a href="#mise-projen.BootstrapFilePhase.POST_HYPHEN_PACKAGES">POST_HYPHEN_PACKAGES</a></code> | post-packages. |

---

##### `PRE_HYPHEN_PACKAGES` <a name="PRE_HYPHEN_PACKAGES" id="mise-projen.BootstrapFilePhase.PRE_HYPHEN_PACKAGES"></a>

pre-packages.

---


##### `POST_HYPHEN_PACKAGES` <a name="POST_HYPHEN_PACKAGES" id="mise-projen.BootstrapFilePhase.POST_HYPHEN_PACKAGES"></a>

post-packages.

---


### BootstrapMacosDockOrientation <a name="BootstrapMacosDockOrientation" id="mise-projen.BootstrapMacosDockOrientation"></a>

Dock screen edge.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.BootstrapMacosDockOrientation.BOTTOM">BOTTOM</a></code> | bottom. |
| <code><a href="#mise-projen.BootstrapMacosDockOrientation.LEFT">LEFT</a></code> | left. |
| <code><a href="#mise-projen.BootstrapMacosDockOrientation.RIGHT">RIGHT</a></code> | right. |

---

##### `BOTTOM` <a name="BOTTOM" id="mise-projen.BootstrapMacosDockOrientation.BOTTOM"></a>

bottom.

---


##### `LEFT` <a name="LEFT" id="mise-projen.BootstrapMacosDockOrientation.LEFT"></a>

left.

---


##### `RIGHT` <a name="RIGHT" id="mise-projen.BootstrapMacosDockOrientation.RIGHT"></a>

right.

---


### BootstrapMacosFinderPreferredViewStyle <a name="BootstrapMacosFinderPreferredViewStyle" id="mise-projen.BootstrapMacosFinderPreferredViewStyle"></a>

Finder preferred view style.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.BootstrapMacosFinderPreferredViewStyle.ICON">ICON</a></code> | icon. |
| <code><a href="#mise-projen.BootstrapMacosFinderPreferredViewStyle.LIST">LIST</a></code> | list. |
| <code><a href="#mise-projen.BootstrapMacosFinderPreferredViewStyle.COLUMN">COLUMN</a></code> | column. |
| <code><a href="#mise-projen.BootstrapMacosFinderPreferredViewStyle.GALLERY">GALLERY</a></code> | gallery. |

---

##### `ICON` <a name="ICON" id="mise-projen.BootstrapMacosFinderPreferredViewStyle.ICON"></a>

icon.

---


##### `LIST` <a name="LIST" id="mise-projen.BootstrapMacosFinderPreferredViewStyle.LIST"></a>

list.

---


##### `COLUMN` <a name="COLUMN" id="mise-projen.BootstrapMacosFinderPreferredViewStyle.COLUMN"></a>

column.

---


##### `GALLERY` <a name="GALLERY" id="mise-projen.BootstrapMacosFinderPreferredViewStyle.GALLERY"></a>

gallery.

---


### MiseTomlSchemaBootstrapComposeBuild <a name="MiseTomlSchemaBootstrapComposeBuild" id="mise-projen.MiseTomlSchemaBootstrapComposeBuild"></a>

auto lets Compose decide, always passes --build, never passes --no-build.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeBuild.AUTO">AUTO</a></code> | auto. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeBuild.ALWAYS">ALWAYS</a></code> | always. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeBuild.NEVER">NEVER</a></code> | never. |

---

##### `AUTO` <a name="AUTO" id="mise-projen.MiseTomlSchemaBootstrapComposeBuild.AUTO"></a>

auto.

---


##### `ALWAYS` <a name="ALWAYS" id="mise-projen.MiseTomlSchemaBootstrapComposeBuild.ALWAYS"></a>

always.

---


##### `NEVER` <a name="NEVER" id="mise-projen.MiseTomlSchemaBootstrapComposeBuild.NEVER"></a>

never.

---


### MiseTomlSchemaBootstrapComposeDownImages <a name="MiseTomlSchemaBootstrapComposeDownImages" id="mise-projen.MiseTomlSchemaBootstrapComposeDownImages"></a>

images compose down removes, passed as --rmi.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeDownImages.LOCAL">LOCAL</a></code> | local. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeDownImages.ALL">ALL</a></code> | all. |

---

##### `LOCAL` <a name="LOCAL" id="mise-projen.MiseTomlSchemaBootstrapComposeDownImages.LOCAL"></a>

local.

---


##### `ALL` <a name="ALL" id="mise-projen.MiseTomlSchemaBootstrapComposeDownImages.ALL"></a>

all.

---


### MiseTomlSchemaBootstrapComposePull <a name="MiseTomlSchemaBootstrapComposePull" id="mise-projen.MiseTomlSchemaBootstrapComposePull"></a>

image pull policy passed to compose up as --pull.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposePull.ALWAYS">ALWAYS</a></code> | always. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposePull.MISSING">MISSING</a></code> | missing. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposePull.NEVER">NEVER</a></code> | never. |

---

##### `ALWAYS` <a name="ALWAYS" id="mise-projen.MiseTomlSchemaBootstrapComposePull.ALWAYS"></a>

always.

---


##### `MISSING` <a name="MISSING" id="mise-projen.MiseTomlSchemaBootstrapComposePull.MISSING"></a>

missing.

---


##### `NEVER` <a name="NEVER" id="mise-projen.MiseTomlSchemaBootstrapComposePull.NEVER"></a>

never.

---


### MiseTomlSchemaBootstrapComposeRecreate <a name="MiseTomlSchemaBootstrapComposeRecreate" id="mise-projen.MiseTomlSchemaBootstrapComposeRecreate"></a>

auto lets Compose decide, always passes --force-recreate, never passes --no-recreate.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeRecreate.AUTO">AUTO</a></code> | auto. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeRecreate.ALWAYS">ALWAYS</a></code> | always. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeRecreate.NEVER">NEVER</a></code> | never. |

---

##### `AUTO` <a name="AUTO" id="mise-projen.MiseTomlSchemaBootstrapComposeRecreate.AUTO"></a>

auto.

---


##### `ALWAYS` <a name="ALWAYS" id="mise-projen.MiseTomlSchemaBootstrapComposeRecreate.ALWAYS"></a>

always.

---


##### `NEVER` <a name="NEVER" id="mise-projen.MiseTomlSchemaBootstrapComposeRecreate.NEVER"></a>

never.

---


### MiseTomlSchemaBootstrapComposeState <a name="MiseTomlSchemaBootstrapComposeState" id="mise-projen.MiseTomlSchemaBootstrapComposeState"></a>

running (compose up), stopped (compose stop, keeping containers and data), or absent (compose down).

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeState.RUNNING">RUNNING</a></code> | running. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeState.STOPPED">STOPPED</a></code> | stopped. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapComposeState.ABSENT">ABSENT</a></code> | absent. |

---

##### `RUNNING` <a name="RUNNING" id="mise-projen.MiseTomlSchemaBootstrapComposeState.RUNNING"></a>

running.

---


##### `STOPPED` <a name="STOPPED" id="mise-projen.MiseTomlSchemaBootstrapComposeState.STOPPED"></a>

stopped.

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.MiseTomlSchemaBootstrapComposeState.ABSENT"></a>

absent.

---


### MiseTomlSchemaBootstrapDirectoriesAcl <a name="MiseTomlSchemaBootstrapDirectoriesAcl" id="mise-projen.MiseTomlSchemaBootstrapDirectoriesAcl"></a>

what an account may do: read (and execute), modify (also write and delete), or full (also change the owner and the access list).

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectoriesAcl.READ">READ</a></code> | read. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectoriesAcl.MODIFY">MODIFY</a></code> | modify. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectoriesAcl.FULL">FULL</a></code> | full. |

---

##### `READ` <a name="READ" id="mise-projen.MiseTomlSchemaBootstrapDirectoriesAcl.READ"></a>

read.

---


##### `MODIFY` <a name="MODIFY" id="mise-projen.MiseTomlSchemaBootstrapDirectoriesAcl.MODIFY"></a>

modify.

---


##### `FULL` <a name="FULL" id="mise-projen.MiseTomlSchemaBootstrapDirectoriesAcl.FULL"></a>

full.

---


### MiseTomlSchemaBootstrapDirectoriesState <a name="MiseTomlSchemaBootstrapDirectoriesState" id="mise-projen.MiseTomlSchemaBootstrapDirectoriesState"></a>

present creates the directory with any missing parents;

absent removes it, which must then be empty unless recursive is set

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectoriesState.PRESENT">PRESENT</a></code> | present. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapDirectoriesState.ABSENT">ABSENT</a></code> | absent. |

---

##### `PRESENT` <a name="PRESENT" id="mise-projen.MiseTomlSchemaBootstrapDirectoriesState.PRESENT"></a>

present.

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.MiseTomlSchemaBootstrapDirectoriesState.ABSENT"></a>

absent.

---


### MiseTomlSchemaBootstrapFilesAcl <a name="MiseTomlSchemaBootstrapFilesAcl" id="mise-projen.MiseTomlSchemaBootstrapFilesAcl"></a>

what an account may do: read (and execute), modify (also write and delete), or full (also change the owner and the access list).

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFilesAcl.READ">READ</a></code> | read. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFilesAcl.MODIFY">MODIFY</a></code> | modify. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFilesAcl.FULL">FULL</a></code> | full. |

---

##### `READ` <a name="READ" id="mise-projen.MiseTomlSchemaBootstrapFilesAcl.READ"></a>

read.

---


##### `MODIFY` <a name="MODIFY" id="mise-projen.MiseTomlSchemaBootstrapFilesAcl.MODIFY"></a>

modify.

---


##### `FULL` <a name="FULL" id="mise-projen.MiseTomlSchemaBootstrapFilesAcl.FULL"></a>

full.

---


### MiseTomlSchemaBootstrapFilesState <a name="MiseTomlSchemaBootstrapFilesState" id="mise-projen.MiseTomlSchemaBootstrapFilesState"></a>

present creates or updates the file;

absent removes it whatever its content

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFilesState.PRESENT">PRESENT</a></code> | present. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapFilesState.ABSENT">ABSENT</a></code> | absent. |

---

##### `PRESENT` <a name="PRESENT" id="mise-projen.MiseTomlSchemaBootstrapFilesState.PRESENT"></a>

present.

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.MiseTomlSchemaBootstrapFilesState.ABSENT"></a>

absent.

---


### MiseTomlSchemaBootstrapGroupsState <a name="MiseTomlSchemaBootstrapGroupsState" id="mise-projen.MiseTomlSchemaBootstrapGroupsState"></a>

whether the group should exist.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapGroupsState.PRESENT">PRESENT</a></code> | present. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapGroupsState.ABSENT">ABSENT</a></code> | absent. |

---

##### `PRESENT` <a name="PRESENT" id="mise-projen.MiseTomlSchemaBootstrapGroupsState.PRESENT"></a>

present.

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.MiseTomlSchemaBootstrapGroupsState.ABSENT"></a>

absent.

---


### MiseTomlSchemaBootstrapLinuxFirewallBackend <a name="MiseTomlSchemaBootstrapLinuxFirewallBackend" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallBackend"></a>

firewall backend;

auto reuses managed or active host infrastructure

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallBackend.AUTO">AUTO</a></code> | auto. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallBackend.UFW">UFW</a></code> | ufw. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallBackend.FIREWALLD">FIREWALLD</a></code> | firewalld. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallBackend.NFTABLES">NFTABLES</a></code> | nftables. |

---

##### `AUTO` <a name="AUTO" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallBackend.AUTO"></a>

auto.

---


##### `UFW` <a name="UFW" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallBackend.UFW"></a>

ufw.

---


##### `FIREWALLD` <a name="FIREWALLD" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallBackend.FIREWALLD"></a>

firewalld.

---


##### `NFTABLES` <a name="NFTABLES" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallBackend.NFTABLES"></a>

nftables.

---


### MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming <a name="MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming"></a>

default action for incoming traffic.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming.ALLOW">ALLOW</a></code> | allow. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming.DENY">DENY</a></code> | deny. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming.REJECT">REJECT</a></code> | reject. |

---

##### `ALLOW` <a name="ALLOW" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming.ALLOW"></a>

allow.

---


##### `DENY` <a name="DENY" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming.DENY"></a>

deny.

---


##### `REJECT` <a name="REJECT" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultIncoming.REJECT"></a>

reject.

---


### MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing <a name="MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing"></a>

default action for outgoing traffic.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing.ALLOW">ALLOW</a></code> | allow. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing.DENY">DENY</a></code> | deny. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing.REJECT">REJECT</a></code> | reject. |

---

##### `ALLOW` <a name="ALLOW" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing.ALLOW"></a>

allow.

---


##### `DENY` <a name="DENY" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing.DENY"></a>

deny.

---


##### `REJECT` <a name="REJECT" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallDefaultOutgoing.REJECT"></a>

reject.

---


### MiseTomlSchemaBootstrapLinuxFirewallRulesAction <a name="MiseTomlSchemaBootstrapLinuxFirewallRulesAction" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesAction"></a>

what to do with matching traffic;

limit needs incoming TCP and is not available on firewalld

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesAction.ALLOW">ALLOW</a></code> | allow. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesAction.LIMIT">LIMIT</a></code> | limit. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesAction.DENY">DENY</a></code> | deny. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesAction.REJECT">REJECT</a></code> | reject. |

---

##### `ALLOW` <a name="ALLOW" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesAction.ALLOW"></a>

allow.

---


##### `LIMIT` <a name="LIMIT" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesAction.LIMIT"></a>

limit.

---


##### `DENY` <a name="DENY" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesAction.DENY"></a>

deny.

---


##### `REJECT` <a name="REJECT" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesAction.REJECT"></a>

reject.

---


### MiseTomlSchemaBootstrapLinuxFirewallRulesDirection <a name="MiseTomlSchemaBootstrapLinuxFirewallRulesDirection" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesDirection"></a>

traffic direction the rule matches.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesDirection.INCOMING">INCOMING</a></code> | incoming. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesDirection.OUTGOING">OUTGOING</a></code> | outgoing. |

---

##### `INCOMING` <a name="INCOMING" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesDirection.INCOMING"></a>

incoming.

---


##### `OUTGOING` <a name="OUTGOING" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesDirection.OUTGOING"></a>

outgoing.

---


### MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol <a name="MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol"></a>

protocol to match;

any when unset, and UFW supports only tcp and udp

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol.TCP">TCP</a></code> | tcp. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol.UDP">UDP</a></code> | udp. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol.SCTP">SCTP</a></code> | sctp. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol.DCCP">DCCP</a></code> | dccp. |

---

##### `TCP` <a name="TCP" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol.TCP"></a>

tcp.

---


##### `UDP` <a name="UDP" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol.UDP"></a>

udp.

---


##### `SCTP` <a name="SCTP" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol.SCTP"></a>

sctp.

---


##### `DCCP` <a name="DCCP" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesProtocol.DCCP"></a>

dccp.

---


### MiseTomlSchemaBootstrapLinuxFirewallRulesState <a name="MiseTomlSchemaBootstrapLinuxFirewallRulesState" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesState"></a>

present adds the rule;

absent removes a rule mise added earlier

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesState.PRESENT">PRESENT</a></code> | present. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesState.ABSENT">ABSENT</a></code> | absent. |

---

##### `PRESENT` <a name="PRESENT" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesState.PRESENT"></a>

present.

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallRulesState.ABSENT"></a>

absent.

---


### MiseTomlSchemaBootstrapLinuxFirewallState <a name="MiseTomlSchemaBootstrapLinuxFirewallState" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallState"></a>

desired lifecycle of mise-managed firewall state.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallState.ENABLED">ENABLED</a></code> | enabled. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallState.DISABLED">DISABLED</a></code> | disabled. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxFirewallState.ABSENT">ABSENT</a></code> | absent. |

---

##### `ENABLED` <a name="ENABLED" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallState.ENABLED"></a>

enabled.

---


##### `DISABLED` <a name="DISABLED" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallState.DISABLED"></a>

disabled.

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.MiseTomlSchemaBootstrapLinuxFirewallState.ABSENT"></a>

absent.

---


### MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout <a name="MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout"></a>

what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout.FAIL">FAIL</a></code> | fail. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout.SKIP">SKIP</a></code> | skip. |

---

##### `FAIL` <a name="FAIL" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout.FAIL"></a>

fail.

---


##### `SKIP` <a name="SKIP" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsRestartWhenOnTimeout.SKIP"></a>

skip.

---


### MiseTomlSchemaBootstrapLinuxSystemdUnitsState <a name="MiseTomlSchemaBootstrapLinuxSystemdUnitsState" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsState"></a>

present writes and manages the unit;

absent stops, disables, and removes both dev.mise.<name>.service and dev.mise.<name>.timer

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsState.PRESENT">PRESENT</a></code> | present. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsState.ABSENT">ABSENT</a></code> | absent. |

---

##### `PRESENT` <a name="PRESENT" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsState.PRESENT"></a>

present.

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsState.ABSENT"></a>

absent.

---


### MiseTomlSchemaBootstrapLinuxSystemdUnitsType <a name="MiseTomlSchemaBootstrapLinuxSystemdUnitsType" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType"></a>

write Type in the [Service] section.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.SIMPLE">SIMPLE</a></code> | simple. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.EXEC">EXEC</a></code> | exec. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.FORKING">FORKING</a></code> | forking. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.ONESHOT">ONESHOT</a></code> | oneshot. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.DBUS">DBUS</a></code> | dbus. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.NOTIFY">NOTIFY</a></code> | notify. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.NOTIFY_HYPHEN_RELOAD">NOTIFY_HYPHEN_RELOAD</a></code> | notify-reload. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.IDLE">IDLE</a></code> | idle. |

---

##### `SIMPLE` <a name="SIMPLE" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.SIMPLE"></a>

simple.

---


##### `EXEC` <a name="EXEC" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.EXEC"></a>

exec.

---


##### `FORKING` <a name="FORKING" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.FORKING"></a>

forking.

---


##### `ONESHOT` <a name="ONESHOT" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.ONESHOT"></a>

oneshot.

---


##### `DBUS` <a name="DBUS" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.DBUS"></a>

dbus.

---


##### `NOTIFY` <a name="NOTIFY" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.NOTIFY"></a>

notify.

---


##### `NOTIFY_HYPHEN_RELOAD` <a name="NOTIFY_HYPHEN_RELOAD" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.NOTIFY_HYPHEN_RELOAD"></a>

notify-reload.

---


##### `IDLE` <a name="IDLE" id="mise-projen.MiseTomlSchemaBootstrapLinuxSystemdUnitsType.IDLE"></a>

idle.

---


### MiseTomlSchemaBootstrapMacosDefaultsEntriesHost <a name="MiseTomlSchemaBootstrapMacosDefaultsEntriesHost" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesHost"></a>

any writes the preference for every host;

current writes it for this machine only, like defaults -currentHost

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesHost.ANY">ANY</a></code> | any. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesHost.CURRENT">CURRENT</a></code> | current. |

---

##### `ANY` <a name="ANY" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesHost.ANY"></a>

any.

---


##### `CURRENT` <a name="CURRENT" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesHost.CURRENT"></a>

current.

---


### MiseTomlSchemaBootstrapMacosDefaultsEntriesScope <a name="MiseTomlSchemaBootstrapMacosDefaultsEntriesScope" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesScope"></a>

user writes the preference of the user running bootstrap;

system writes the machine-wide preference in /Library/Preferences that every user reads, with sudo

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesScope.USER">USER</a></code> | user. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesScope.SYSTEM">SYSTEM</a></code> | system. |

---

##### `USER` <a name="USER" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesScope.USER"></a>

user.

---


##### `SYSTEM` <a name="SYSTEM" id="mise-projen.MiseTomlSchemaBootstrapMacosDefaultsEntriesScope.SYSTEM"></a>

system.

---


### MiseTomlSchemaBootstrapMacosFirewallApps <a name="MiseTomlSchemaBootstrapMacosFirewallApps" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewallApps"></a>

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewallApps.ALLOW">ALLOW</a></code> | allow incoming connections to the application (allow). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewallApps.BLOCK">BLOCK</a></code> | block incoming connections to the application (block). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewallApps.ABSENT">ABSENT</a></code> | remove the application from the firewall's list (absent). |

---

##### `ALLOW` <a name="ALLOW" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewallApps.ALLOW"></a>

allow incoming connections to the application (allow).

---


##### `BLOCK` <a name="BLOCK" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewallApps.BLOCK"></a>

block incoming connections to the application (block).

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewallApps.ABSENT"></a>

remove the application from the firewall's list (absent).

---


### MiseTomlSchemaBootstrapMacosFirewallState <a name="MiseTomlSchemaBootstrapMacosFirewallState" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewallState"></a>

turn the Application Firewall on or off.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewallState.ENABLED">ENABLED</a></code> | enabled. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosFirewallState.DISABLED">DISABLED</a></code> | disabled. |

---

##### `ENABLED` <a name="ENABLED" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewallState.ENABLED"></a>

enabled.

---


##### `DISABLED` <a name="DISABLED" id="mise-projen.MiseTomlSchemaBootstrapMacosFirewallState.DISABLED"></a>

disabled.

---


### MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType <a name="MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType"></a>

write ProcessType, the scheduling band launchd runs the job in.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType.BACKGROUND">BACKGROUND</a></code> | Background. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType.STANDARD">STANDARD</a></code> | Standard. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType.ADAPTIVE">ADAPTIVE</a></code> | Adaptive. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType.INTERACTIVE">INTERACTIVE</a></code> | Interactive. |

---

##### `BACKGROUND` <a name="BACKGROUND" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType.BACKGROUND"></a>

Background.

---


##### `STANDARD` <a name="STANDARD" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType.STANDARD"></a>

Standard.

---


##### `ADAPTIVE` <a name="ADAPTIVE" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType.ADAPTIVE"></a>

Adaptive.

---


##### `INTERACTIVE` <a name="INTERACTIVE" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsProcessType.INTERACTIVE"></a>

Interactive.

---


### MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout <a name="MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout"></a>

what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout.FAIL">FAIL</a></code> | fail. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout.SKIP">SKIP</a></code> | skip. |

---

##### `FAIL` <a name="FAIL" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout.FAIL"></a>

fail.

---


##### `SKIP` <a name="SKIP" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdAgentsRestartWhenOnTimeout.SKIP"></a>

skip.

---


### MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType <a name="MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType"></a>

write ProcessType, the scheduling band launchd runs the job in.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType.BACKGROUND">BACKGROUND</a></code> | Background. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType.STANDARD">STANDARD</a></code> | Standard. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType.ADAPTIVE">ADAPTIVE</a></code> | Adaptive. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType.INTERACTIVE">INTERACTIVE</a></code> | Interactive. |

---

##### `BACKGROUND` <a name="BACKGROUND" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType.BACKGROUND"></a>

Background.

---


##### `STANDARD` <a name="STANDARD" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType.STANDARD"></a>

Standard.

---


##### `ADAPTIVE` <a name="ADAPTIVE" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType.ADAPTIVE"></a>

Adaptive.

---


##### `INTERACTIVE` <a name="INTERACTIVE" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsProcessType.INTERACTIVE"></a>

Interactive.

---


### MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout <a name="MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout"></a>

what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout.FAIL">FAIL</a></code> | fail. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout.SKIP">SKIP</a></code> | skip. |

---

##### `FAIL` <a name="FAIL" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout.FAIL"></a>

fail.

---


##### `SKIP` <a name="SKIP" id="mise-projen.MiseTomlSchemaBootstrapMacosLaunchdDaemonsRestartWhenOnTimeout.SKIP"></a>

skip.

---


### MiseTomlSchemaBootstrapServicesBuiltin <a name="MiseTomlSchemaBootstrapServicesBuiltin" id="mise-projen.MiseTomlSchemaBootstrapServicesBuiltin"></a>

A mise-provided user service.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesBuiltin.HISTORY_HYPHEN_WATCH">HISTORY_HYPHEN_WATCH</a></code> | history-watch. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesBuiltin.TOOL_HYPHEN_UPDATE">TOOL_HYPHEN_UPDATE</a></code> | tool-update. |

---

##### `HISTORY_HYPHEN_WATCH` <a name="HISTORY_HYPHEN_WATCH" id="mise-projen.MiseTomlSchemaBootstrapServicesBuiltin.HISTORY_HYPHEN_WATCH"></a>

history-watch.

---


##### `TOOL_HYPHEN_UPDATE` <a name="TOOL_HYPHEN_UPDATE" id="mise-projen.MiseTomlSchemaBootstrapServicesBuiltin.TOOL_HYPHEN_UPDATE"></a>

tool-update.

---


### MiseTomlSchemaBootstrapServicesOnChange <a name="MiseTomlSchemaBootstrapServicesOnChange" id="mise-projen.MiseTomlSchemaBootstrapServicesOnChange"></a>

what a running service does when a managed file that notifies it changes;

system scope only

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesOnChange.RELOAD">RELOAD</a></code> | reload. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesOnChange.RESTART">RESTART</a></code> | restart. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesOnChange.RELOAD_UNDERSCORE_OR_UNDERSCORE_RESTART">RELOAD_UNDERSCORE_OR_UNDERSCORE_RESTART</a></code> | reload_or_restart. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesOnChange.NONE">NONE</a></code> | none. |

---

##### `RELOAD` <a name="RELOAD" id="mise-projen.MiseTomlSchemaBootstrapServicesOnChange.RELOAD"></a>

reload.

---


##### `RESTART` <a name="RESTART" id="mise-projen.MiseTomlSchemaBootstrapServicesOnChange.RESTART"></a>

restart.

---


##### `RELOAD_UNDERSCORE_OR_UNDERSCORE_RESTART` <a name="RELOAD_UNDERSCORE_OR_UNDERSCORE_RESTART" id="mise-projen.MiseTomlSchemaBootstrapServicesOnChange.RELOAD_UNDERSCORE_OR_UNDERSCORE_RESTART"></a>

reload_or_restart.

---


##### `NONE` <a name="NONE" id="mise-projen.MiseTomlSchemaBootstrapServicesOnChange.NONE"></a>

none.

---


### MiseTomlSchemaBootstrapServicesRestart <a name="MiseTomlSchemaBootstrapServicesRestart" id="mise-projen.MiseTomlSchemaBootstrapServicesRestart"></a>

when to restart the process after it exits: on-failure, always, or never;

on Windows, always and on-failure both retry failed runs only; user scope only

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestart.ALWAYS">ALWAYS</a></code> | always. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestart.ON_HYPHEN_FAILURE">ON_HYPHEN_FAILURE</a></code> | on-failure. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestart.NEVER">NEVER</a></code> | never. |

---

##### `ALWAYS` <a name="ALWAYS" id="mise-projen.MiseTomlSchemaBootstrapServicesRestart.ALWAYS"></a>

always.

---


##### `ON_HYPHEN_FAILURE` <a name="ON_HYPHEN_FAILURE" id="mise-projen.MiseTomlSchemaBootstrapServicesRestart.ON_HYPHEN_FAILURE"></a>

on-failure.

---


##### `NEVER` <a name="NEVER" id="mise-projen.MiseTomlSchemaBootstrapServicesRestart.NEVER"></a>

never.

---


### MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout <a name="MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout" id="mise-projen.MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout"></a>

what happens when the check has not passed within timeout: fail stops with an error, skip leaves the service as it is, running its old definition, and reports it as pending.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout.FAIL">FAIL</a></code> | fail. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout.SKIP">SKIP</a></code> | skip. |

---

##### `FAIL` <a name="FAIL" id="mise-projen.MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout.FAIL"></a>

fail.

---


##### `SKIP` <a name="SKIP" id="mise-projen.MiseTomlSchemaBootstrapServicesRestartWhenOnTimeout.SKIP"></a>

skip.

---


### MiseTomlSchemaBootstrapServicesScope <a name="MiseTomlSchemaBootstrapServicesScope" id="mise-projen.MiseTomlSchemaBootstrapServicesScope"></a>

Defaults to system;

builtin implies user

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesScope.SYSTEM">SYSTEM</a></code> | system. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesScope.USER">USER</a></code> | user. |

---

##### `SYSTEM` <a name="SYSTEM" id="mise-projen.MiseTomlSchemaBootstrapServicesScope.SYSTEM"></a>

system.

---


##### `USER` <a name="USER" id="mise-projen.MiseTomlSchemaBootstrapServicesScope.USER"></a>

user.

---


### MiseTomlSchemaBootstrapServicesState <a name="MiseTomlSchemaBootstrapServicesState" id="mise-projen.MiseTomlSchemaBootstrapServicesState"></a>

running or stopped;

absent removes a user service's definition (user scope only); unchanged sets enabled without starting or stopping the service (system services and existing user units only)

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesState.RUNNING">RUNNING</a></code> | running. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesState.STOPPED">STOPPED</a></code> | stopped. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesState.ABSENT">ABSENT</a></code> | absent. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapServicesState.UNCHANGED">UNCHANGED</a></code> | unchanged. |

---

##### `RUNNING` <a name="RUNNING" id="mise-projen.MiseTomlSchemaBootstrapServicesState.RUNNING"></a>

running.

---


##### `STOPPED` <a name="STOPPED" id="mise-projen.MiseTomlSchemaBootstrapServicesState.STOPPED"></a>

stopped.

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.MiseTomlSchemaBootstrapServicesState.ABSENT"></a>

absent.

---


##### `UNCHANGED` <a name="UNCHANGED" id="mise-projen.MiseTomlSchemaBootstrapServicesState.UNCHANGED"></a>

unchanged.

---


### MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost <a name="MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost"></a>

any writes the preference for every host;

current writes it for this machine only, like defaults -currentHost

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost.ANY">ANY</a></code> | any. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost.CURRENT">CURRENT</a></code> | current. |

---

##### `ANY` <a name="ANY" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost.ANY"></a>

any.

---


##### `CURRENT` <a name="CURRENT" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesHost.CURRENT"></a>

current.

---


### MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope <a name="MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope"></a>

user writes the preference of the user running bootstrap;

system writes the machine-wide preference in /Library/Preferences that every user reads, with sudo

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope.USER">USER</a></code> | user. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope.SYSTEM">SYSTEM</a></code> | system. |

---

##### `USER` <a name="USER" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope.USER"></a>

user.

---


##### `SYSTEM` <a name="SYSTEM" id="mise-projen.MiseTomlSchemaBootstrapSettingsMacosDefaultsEntriesScope.SYSTEM"></a>

system.

---


### MiseTomlSchemaBootstrapSshAuthorizedKeysMode <a name="MiseTomlSchemaBootstrapSshAuthorizedKeysMode" id="mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeysMode"></a>

"ensure" adds the declared keys and keeps the others;

"exact" writes only the declared keys and removes every other one, after a backup

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeysMode.ENSURE">ENSURE</a></code> | add the declared keys that are missing and keep every other key (ensure). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeysMode.EXACT">EXACT</a></code> | keep only the declared keys; |

---

##### `ENSURE` <a name="ENSURE" id="mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeysMode.ENSURE"></a>

add the declared keys that are missing and keep every other key (ensure).

---


##### `EXACT` <a name="EXACT" id="mise-projen.MiseTomlSchemaBootstrapSshAuthorizedKeysMode.EXACT"></a>

keep only the declared keys;

the previous file is saved next to it first (exact)

---


### MiseTomlSchemaBootstrapUsersState <a name="MiseTomlSchemaBootstrapUsersState" id="mise-projen.MiseTomlSchemaBootstrapUsersState"></a>

whether the user should exist.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsersState.PRESENT">PRESENT</a></code> | present. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapUsersState.ABSENT">ABSENT</a></code> | absent. |

---

##### `PRESENT` <a name="PRESENT" id="mise-projen.MiseTomlSchemaBootstrapUsersState.PRESENT"></a>

present.

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.MiseTomlSchemaBootstrapUsersState.ABSENT"></a>

absent.

---


### MiseTomlSchemaBootstrapWindowsFirewallRulesAction <a name="MiseTomlSchemaBootstrapWindowsFirewallRulesAction" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesAction"></a>

what to do with matching traffic;

deny wins over every allow rule

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesAction.ALLOW">ALLOW</a></code> | let matching traffic through (allow). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesAction.DENY">DENY</a></code> | block matching traffic, also when another rule allows it (deny). |

---

##### `ALLOW` <a name="ALLOW" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesAction.ALLOW"></a>

let matching traffic through (allow).

---


##### `DENY` <a name="DENY" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesAction.DENY"></a>

block matching traffic, also when another rule allows it (deny).

---


### MiseTomlSchemaBootstrapWindowsFirewallRulesDirection <a name="MiseTomlSchemaBootstrapWindowsFirewallRulesDirection" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesDirection"></a>

traffic direction the rule matches.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesDirection.INCOMING">INCOMING</a></code> | incoming. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesDirection.OUTGOING">OUTGOING</a></code> | outgoing. |

---

##### `INCOMING` <a name="INCOMING" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesDirection.INCOMING"></a>

incoming.

---


##### `OUTGOING` <a name="OUTGOING" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesDirection.OUTGOING"></a>

outgoing.

---


### MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles <a name="MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles"></a>

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles.DOMAIN">DOMAIN</a></code> | networks where the computer reaches its domain (domain). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles.PRIVATE">PRIVATE</a></code> | networks marked as private (private). |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles.PUBLIC">PUBLIC</a></code> | all other networks (public). |

---

##### `DOMAIN` <a name="DOMAIN" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles.DOMAIN"></a>

networks where the computer reaches its domain (domain).

---


##### `PRIVATE` <a name="PRIVATE" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles.PRIVATE"></a>

networks marked as private (private).

---


##### `PUBLIC` <a name="PUBLIC" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProfiles.PUBLIC"></a>

all other networks (public).

---


### MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol <a name="MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol"></a>

protocol to match;

any when unset

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol.TCP">TCP</a></code> | tcp. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol.UDP">UDP</a></code> | udp. |

---

##### `TCP` <a name="TCP" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol.TCP"></a>

tcp.

---


##### `UDP` <a name="UDP" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesProtocol.UDP"></a>

udp.

---


### MiseTomlSchemaBootstrapWindowsFirewallRulesState <a name="MiseTomlSchemaBootstrapWindowsFirewallRulesState" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesState"></a>

present adds the rule;

absent removes a rule mise added earlier

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesState.PRESENT">PRESENT</a></code> | present. |
| <code><a href="#mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesState.ABSENT">ABSENT</a></code> | absent. |

---

##### `PRESENT` <a name="PRESENT" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesState.PRESENT"></a>

present.

---


##### `ABSENT` <a name="ABSENT" id="mise-projen.MiseTomlSchemaBootstrapWindowsFirewallRulesState.ABSENT"></a>

absent.

---


### MiseTomlSchemaDaemonProvidersPreset <a name="MiseTomlSchemaDaemonProvidersPreset" id="mise-projen.MiseTomlSchemaDaemonProvidersPreset"></a>

Service preset that runs the server.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonProvidersPreset.POSTGRES">POSTGRES</a></code> | postgres. |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonProvidersPreset.COCKROACHDB">COCKROACHDB</a></code> | cockroachdb. |
| <code><a href="#mise-projen.MiseTomlSchemaDaemonProvidersPreset.NATS">NATS</a></code> | nats. |

---

##### `POSTGRES` <a name="POSTGRES" id="mise-projen.MiseTomlSchemaDaemonProvidersPreset.POSTGRES"></a>

postgres.

---


##### `COCKROACHDB` <a name="COCKROACHDB" id="mise-projen.MiseTomlSchemaDaemonProvidersPreset.COCKROACHDB"></a>

cockroachdb.

---


##### `NATS` <a name="NATS" id="mise-projen.MiseTomlSchemaDaemonProvidersPreset.NATS"></a>

nats.

---


### MiseTomlSchemaDotfileGroupsManifest <a name="MiseTomlSchemaDotfileGroupsManifest" id="mise-projen.MiseTomlSchemaDotfileGroupsManifest"></a>

source manifest used to select managed files from the tree.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroupsManifest.GIT">GIT</a></code> | git. |

---

##### `GIT` <a name="GIT" id="mise-projen.MiseTomlSchemaDotfileGroupsManifest.GIT"></a>

git.

---


### MiseTomlSchemaDotfileGroupsMode <a name="MiseTomlSchemaDotfileGroupsMode" id="mise-projen.MiseTomlSchemaDotfileGroupsMode"></a>

how the tree is deployed.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroupsMode.SYMLINK_HYPHEN_EACH">SYMLINK_HYPHEN_EACH</a></code> | symlink-each. |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroupsMode.COPY">COPY</a></code> | copy. |
| <code><a href="#mise-projen.MiseTomlSchemaDotfileGroupsMode.SYMLINK">SYMLINK</a></code> | symlink. |

---

##### `SYMLINK_HYPHEN_EACH` <a name="SYMLINK_HYPHEN_EACH" id="mise-projen.MiseTomlSchemaDotfileGroupsMode.SYMLINK_HYPHEN_EACH"></a>

symlink-each.

---


##### `COPY` <a name="COPY" id="mise-projen.MiseTomlSchemaDotfileGroupsMode.COPY"></a>

copy.

---


##### `SYMLINK` <a name="SYMLINK" id="mise-projen.MiseTomlSchemaDotfileGroupsMode.SYMLINK"></a>

symlink.

---


### MiseTomlSchemaUpgradePrsGroupsBreaking <a name="MiseTomlSchemaUpgradePrsGroupsBreaking" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsBreaking"></a>

"separate" opens a pull request of its own, on the <group branch>--<provider>/<package> branch, for each package update its provider calls breaking;

"grouped" opens one for all of them, on the <group branch>--breaking branch; tools are never split

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsBreaking.TOGETHER">TOGETHER</a></code> | breaking updates stay in the group's pull request (together). |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsBreaking.SEPARATE">SEPARATE</a></code> | each breaking update gets a pull request of its own (separate). |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsBreaking.GROUPED">GROUPED</a></code> | the group's breaking updates share one pull request, apart from its other updates (grouped). |

---

##### `TOGETHER` <a name="TOGETHER" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsBreaking.TOGETHER"></a>

breaking updates stay in the group's pull request (together).

---


##### `SEPARATE` <a name="SEPARATE" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsBreaking.SEPARATE"></a>

each breaking update gets a pull request of its own (separate).

---


##### `GROUPED` <a name="GROUPED" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsBreaking.GROUPED"></a>

the group's breaking updates share one pull request, apart from its other updates (grouped).

---


### MiseTomlSchemaUpgradePrsGroupsSchedule <a name="MiseTomlSchemaUpgradePrsGroupsSchedule" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule"></a>

a day of the week in UTC, or "daily" for all of them.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.DAILY">DAILY</a></code> | daily. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.MONDAY">MONDAY</a></code> | monday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.TUESDAY">TUESDAY</a></code> | tuesday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.WEDNESDAY">WEDNESDAY</a></code> | wednesday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.THURSDAY">THURSDAY</a></code> | thursday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.FRIDAY">FRIDAY</a></code> | friday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.SATURDAY">SATURDAY</a></code> | saturday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.SUNDAY">SUNDAY</a></code> | sunday. |

---

##### `DAILY` <a name="DAILY" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.DAILY"></a>

daily.

---


##### `MONDAY` <a name="MONDAY" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.MONDAY"></a>

monday.

---


##### `TUESDAY` <a name="TUESDAY" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.TUESDAY"></a>

tuesday.

---


##### `WEDNESDAY` <a name="WEDNESDAY" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.WEDNESDAY"></a>

wednesday.

---


##### `THURSDAY` <a name="THURSDAY" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.THURSDAY"></a>

thursday.

---


##### `FRIDAY` <a name="FRIDAY" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.FRIDAY"></a>

friday.

---


##### `SATURDAY` <a name="SATURDAY" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.SATURDAY"></a>

saturday.

---


##### `SUNDAY` <a name="SUNDAY" id="mise-projen.MiseTomlSchemaUpgradePrsGroupsSchedule.SUNDAY"></a>

sunday.

---


### MiseTomlSchemaUpgradePrsSchedule <a name="MiseTomlSchemaUpgradePrsSchedule" id="mise-projen.MiseTomlSchemaUpgradePrsSchedule"></a>

a day of the week in UTC, or "daily" for all of them.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsSchedule.DAILY">DAILY</a></code> | daily. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsSchedule.MONDAY">MONDAY</a></code> | monday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsSchedule.TUESDAY">TUESDAY</a></code> | tuesday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsSchedule.WEDNESDAY">WEDNESDAY</a></code> | wednesday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsSchedule.THURSDAY">THURSDAY</a></code> | thursday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsSchedule.FRIDAY">FRIDAY</a></code> | friday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsSchedule.SATURDAY">SATURDAY</a></code> | saturday. |
| <code><a href="#mise-projen.MiseTomlSchemaUpgradePrsSchedule.SUNDAY">SUNDAY</a></code> | sunday. |

---

##### `DAILY` <a name="DAILY" id="mise-projen.MiseTomlSchemaUpgradePrsSchedule.DAILY"></a>

daily.

---


##### `MONDAY` <a name="MONDAY" id="mise-projen.MiseTomlSchemaUpgradePrsSchedule.MONDAY"></a>

monday.

---


##### `TUESDAY` <a name="TUESDAY" id="mise-projen.MiseTomlSchemaUpgradePrsSchedule.TUESDAY"></a>

tuesday.

---


##### `WEDNESDAY` <a name="WEDNESDAY" id="mise-projen.MiseTomlSchemaUpgradePrsSchedule.WEDNESDAY"></a>

wednesday.

---


##### `THURSDAY` <a name="THURSDAY" id="mise-projen.MiseTomlSchemaUpgradePrsSchedule.THURSDAY"></a>

thursday.

---


##### `FRIDAY` <a name="FRIDAY" id="mise-projen.MiseTomlSchemaUpgradePrsSchedule.FRIDAY"></a>

friday.

---


##### `SATURDAY` <a name="SATURDAY" id="mise-projen.MiseTomlSchemaUpgradePrsSchedule.SATURDAY"></a>

saturday.

---


##### `SUNDAY` <a name="SUNDAY" id="mise-projen.MiseTomlSchemaUpgradePrsSchedule.SUNDAY"></a>

sunday.

---


### SettingsColorTheme <a name="SettingsColorTheme" id="mise-projen.SettingsColorTheme"></a>

Color theme for interactive prompts, such as the task picker in `mise run`.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsColorTheme.AUTO">AUTO</a></code> | auto. |
| <code><a href="#mise-projen.SettingsColorTheme.DEFAULT">DEFAULT</a></code> | default. |
| <code><a href="#mise-projen.SettingsColorTheme.CHARM">CHARM</a></code> | charm. |
| <code><a href="#mise-projen.SettingsColorTheme.BASE16">BASE16</a></code> | base16. |
| <code><a href="#mise-projen.SettingsColorTheme.CATPPUCCIN">CATPPUCCIN</a></code> | catppuccin. |
| <code><a href="#mise-projen.SettingsColorTheme.DRACULA">DRACULA</a></code> | dracula. |

---

##### `AUTO` <a name="AUTO" id="mise-projen.SettingsColorTheme.AUTO"></a>

auto.

---


##### `DEFAULT` <a name="DEFAULT" id="mise-projen.SettingsColorTheme.DEFAULT"></a>

default.

---


##### `CHARM` <a name="CHARM" id="mise-projen.SettingsColorTheme.CHARM"></a>

charm.

---


##### `BASE16` <a name="BASE16" id="mise-projen.SettingsColorTheme.BASE16"></a>

base16.

---


##### `CATPPUCCIN` <a name="CATPPUCCIN" id="mise-projen.SettingsColorTheme.CATPPUCCIN"></a>

catppuccin.

---


##### `DRACULA` <a name="DRACULA" id="mise-projen.SettingsColorTheme.DRACULA"></a>

dracula.

---


### SettingsDotfilesDefaultMode <a name="SettingsDotfilesDefaultMode" id="mise-projen.SettingsDotfilesDefaultMode"></a>

Mode for `[dotfiles]` entries that do not set `mode`.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsDotfilesDefaultMode.SYMLINK">SYMLINK</a></code> | symlink. |
| <code><a href="#mise-projen.SettingsDotfilesDefaultMode.SYMLINK_HYPHEN_EACH">SYMLINK_HYPHEN_EACH</a></code> | symlink-each. |
| <code><a href="#mise-projen.SettingsDotfilesDefaultMode.COPY">COPY</a></code> | copy. |
| <code><a href="#mise-projen.SettingsDotfilesDefaultMode.TEMPLATE">TEMPLATE</a></code> | template. |

---

##### `SYMLINK` <a name="SYMLINK" id="mise-projen.SettingsDotfilesDefaultMode.SYMLINK"></a>

symlink.

---


##### `SYMLINK_HYPHEN_EACH` <a name="SYMLINK_HYPHEN_EACH" id="mise-projen.SettingsDotfilesDefaultMode.SYMLINK_HYPHEN_EACH"></a>

symlink-each.

---


##### `COPY` <a name="COPY" id="mise-projen.SettingsDotfilesDefaultMode.COPY"></a>

copy.

---


##### `TEMPLATE` <a name="TEMPLATE" id="mise-projen.SettingsDotfilesDefaultMode.TEMPLATE"></a>

template.

---


### SettingsErlangPrecompiledOs <a name="SettingsErlangPrecompiledOs" id="mise-projen.SettingsErlangPrecompiledOs"></a>

Ubuntu release whose precompiled Erlang build from builds.hex.pm mise installs on Linux.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsErlangPrecompiledOs.UBUNTU_HYPHEN_20_04">UBUNTU_HYPHEN_20_04</a></code> | ubuntu-20.04. |
| <code><a href="#mise-projen.SettingsErlangPrecompiledOs.UBUNTU_HYPHEN_22_04">UBUNTU_HYPHEN_22_04</a></code> | ubuntu-22.04. |
| <code><a href="#mise-projen.SettingsErlangPrecompiledOs.UBUNTU_HYPHEN_24_04">UBUNTU_HYPHEN_24_04</a></code> | ubuntu-24.04. |
| <code><a href="#mise-projen.SettingsErlangPrecompiledOs.UBUNTU_HYPHEN_26_04">UBUNTU_HYPHEN_26_04</a></code> | ubuntu-26.04. |

---

##### `UBUNTU_HYPHEN_20_04` <a name="UBUNTU_HYPHEN_20_04" id="mise-projen.SettingsErlangPrecompiledOs.UBUNTU_HYPHEN_20_04"></a>

ubuntu-20.04.

---


##### `UBUNTU_HYPHEN_22_04` <a name="UBUNTU_HYPHEN_22_04" id="mise-projen.SettingsErlangPrecompiledOs.UBUNTU_HYPHEN_22_04"></a>

ubuntu-22.04.

---


##### `UBUNTU_HYPHEN_24_04` <a name="UBUNTU_HYPHEN_24_04" id="mise-projen.SettingsErlangPrecompiledOs.UBUNTU_HYPHEN_24_04"></a>

ubuntu-24.04.

---


##### `UBUNTU_HYPHEN_26_04` <a name="UBUNTU_HYPHEN_26_04" id="mise-projen.SettingsErlangPrecompiledOs.UBUNTU_HYPHEN_26_04"></a>

ubuntu-26.04.

---


### SettingsGithubRelayLogFormat <a name="SettingsGithubRelayLogFormat" id="mise-projen.SettingsGithubRelayLogFormat"></a>

Format of GitHub relay request logs and the end-of-session summary.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsGithubRelayLogFormat.TEXT">TEXT</a></code> | text. |
| <code><a href="#mise-projen.SettingsGithubRelayLogFormat.JSONL">JSONL</a></code> | jsonl. |

---

##### `TEXT` <a name="TEXT" id="mise-projen.SettingsGithubRelayLogFormat.TEXT"></a>

text.

---


##### `JSONL` <a name="JSONL" id="mise-projen.SettingsGithubRelayLogFormat.JSONL"></a>

jsonl.

---


### SettingsHistorySync <a name="SettingsHistorySync" id="mise-projen.SettingsHistorySync"></a>

What the history watcher shares with a connected setup repository on its own.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsHistorySync.SYNC">SYNC</a></code> | sync. |
| <code><a href="#mise-projen.SettingsHistorySync.FETCH_HYPHEN_ONLY">FETCH_HYPHEN_ONLY</a></code> | fetch-only. |
| <code><a href="#mise-projen.SettingsHistorySync.MANUAL">MANUAL</a></code> | manual. |

---

##### `SYNC` <a name="SYNC" id="mise-projen.SettingsHistorySync.SYNC"></a>

sync.

---


##### `FETCH_HYPHEN_ONLY` <a name="FETCH_HYPHEN_ONLY" id="mise-projen.SettingsHistorySync.FETCH_HYPHEN_ONLY"></a>

fetch-only.

---


##### `MANUAL` <a name="MANUAL" id="mise-projen.SettingsHistorySync.MANUAL"></a>

manual.

---


### SettingsHttpCredentialsScheme <a name="SettingsHttpCredentialsScheme" id="mise-projen.SettingsHttpCredentialsScheme"></a>

How to send the secret: `Authorization: Bearer` or HTTP Basic.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsHttpCredentialsScheme.BEARER">BEARER</a></code> | bearer. |
| <code><a href="#mise-projen.SettingsHttpCredentialsScheme.BASIC">BASIC</a></code> | basic. |

---

##### `BEARER` <a name="BEARER" id="mise-projen.SettingsHttpCredentialsScheme.BEARER"></a>

bearer.

---


##### `BASIC` <a name="BASIC" id="mise-projen.SettingsHttpCredentialsScheme.BASIC"></a>

basic.

---


### SettingsInstallLayout <a name="SettingsInstallLayout" id="mise-projen.SettingsInstallLayout"></a>

[experimental] Name installations by what they are (`identity`) instead of `installs/<tool>/<version>` (`legacy`).

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsInstallLayout.LEGACY">LEGACY</a></code> | legacy. |
| <code><a href="#mise-projen.SettingsInstallLayout.IDENTITY">IDENTITY</a></code> | identity. |

---

##### `LEGACY` <a name="LEGACY" id="mise-projen.SettingsInstallLayout.LEGACY"></a>

legacy.

---


##### `IDENTITY` <a name="IDENTITY" id="mise-projen.SettingsInstallLayout.IDENTITY"></a>

identity.

---


### SettingsLibc <a name="SettingsLibc" id="mise-projen.SettingsLibc"></a>

Libc build to install on Linux when a tool publishes both glibc and musl builds.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsLibc.GLIBC">GLIBC</a></code> | glibc. |
| <code><a href="#mise-projen.SettingsLibc.GNU">GNU</a></code> | gnu. |
| <code><a href="#mise-projen.SettingsLibc.MUSL">MUSL</a></code> | musl. |

---

##### `GLIBC` <a name="GLIBC" id="mise-projen.SettingsLibc.GLIBC"></a>

glibc.

---


##### `GNU` <a name="GNU" id="mise-projen.SettingsLibc.GNU"></a>

gnu.

---


##### `MUSL` <a name="MUSL" id="mise-projen.SettingsLibc.MUSL"></a>

musl.

---


### SettingsLockedScopes <a name="SettingsLockedScopes" id="mise-projen.SettingsLockedScopes"></a>

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsLockedScopes.PROJECT">PROJECT</a></code> | project. |
| <code><a href="#mise-projen.SettingsLockedScopes.GLOBAL">GLOBAL</a></code> | global. |
| <code><a href="#mise-projen.SettingsLockedScopes.SYSTEM">SYSTEM</a></code> | system. |

---

##### `PROJECT` <a name="PROJECT" id="mise-projen.SettingsLockedScopes.PROJECT"></a>

project.

---


##### `GLOBAL` <a name="GLOBAL" id="mise-projen.SettingsLockedScopes.GLOBAL"></a>

global.

---


##### `SYSTEM` <a name="SYSTEM" id="mise-projen.SettingsLockedScopes.SYSTEM"></a>

system.

---


### SettingsLockfileMode <a name="SettingsLockfileMode" id="mise-projen.SettingsLockfileMode"></a>

How lockfiles are written: rebuilt from the current requests, or entry by entry.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsLockfileMode.MERGE">MERGE</a></code> | merge. |
| <code><a href="#mise-projen.SettingsLockfileMode.GENERATE">GENERATE</a></code> | generate. |

---

##### `MERGE` <a name="MERGE" id="mise-projen.SettingsLockfileMode.MERGE"></a>

merge.

---


##### `GENERATE` <a name="GENERATE" id="mise-projen.SettingsLockfileMode.GENERATE"></a>

generate.

---


### SettingsLogLevel <a name="SettingsLogLevel" id="mise-projen.SettingsLogLevel"></a>

Log level for mise's own output.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsLogLevel.TRACE">TRACE</a></code> | trace. |
| <code><a href="#mise-projen.SettingsLogLevel.DEBUG">DEBUG</a></code> | debug. |
| <code><a href="#mise-projen.SettingsLogLevel.INFO">INFO</a></code> | info. |
| <code><a href="#mise-projen.SettingsLogLevel.WARN">WARN</a></code> | warn. |
| <code><a href="#mise-projen.SettingsLogLevel.ERROR">ERROR</a></code> | error. |

---

##### `TRACE` <a name="TRACE" id="mise-projen.SettingsLogLevel.TRACE"></a>

trace.

---


##### `DEBUG` <a name="DEBUG" id="mise-projen.SettingsLogLevel.DEBUG"></a>

debug.

---


##### `INFO` <a name="INFO" id="mise-projen.SettingsLogLevel.INFO"></a>

info.

---


##### `WARN` <a name="WARN" id="mise-projen.SettingsLogLevel.WARN"></a>

warn.

---


##### `ERROR` <a name="ERROR" id="mise-projen.SettingsLogLevel.ERROR"></a>

error.

---


### SettingsNpmPackageManager <a name="SettingsNpmPackageManager" id="mise-projen.SettingsNpmPackageManager"></a>

Package manager that installs `npm:` tools.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsNpmPackageManager.AUTO">AUTO</a></code> | auto. |
| <code><a href="#mise-projen.SettingsNpmPackageManager.NPM">NPM</a></code> | npm. |
| <code><a href="#mise-projen.SettingsNpmPackageManager.AUBE">AUBE</a></code> | aube. |
| <code><a href="#mise-projen.SettingsNpmPackageManager.AUBE_UNDERSCORE_CLI">AUBE_UNDERSCORE_CLI</a></code> | aube_cli. |
| <code><a href="#mise-projen.SettingsNpmPackageManager.BUN">BUN</a></code> | bun. |
| <code><a href="#mise-projen.SettingsNpmPackageManager.PNPM">PNPM</a></code> | pnpm. |

---

##### `AUTO` <a name="AUTO" id="mise-projen.SettingsNpmPackageManager.AUTO"></a>

auto.

---


##### `NPM` <a name="NPM" id="mise-projen.SettingsNpmPackageManager.NPM"></a>

npm.

---


##### `AUBE` <a name="AUBE" id="mise-projen.SettingsNpmPackageManager.AUBE"></a>

aube.

---


##### `AUBE_UNDERSCORE_CLI` <a name="AUBE_UNDERSCORE_CLI" id="mise-projen.SettingsNpmPackageManager.AUBE_UNDERSCORE_CLI"></a>

aube_cli.

---


##### `BUN` <a name="BUN" id="mise-projen.SettingsNpmPackageManager.BUN"></a>

bun.

---


##### `PNPM` <a name="PNPM" id="mise-projen.SettingsNpmPackageManager.PNPM"></a>

pnpm.

---


### SettingsPypiKeyringProvider <a name="SettingsPypiKeyringProvider" id="mise-projen.SettingsPypiKeyringProvider"></a>

Read a `pypi:` index password from a `keyring` command when the index URL names a user but no password.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsPypiKeyringProvider.DISABLED">DISABLED</a></code> | disabled. |
| <code><a href="#mise-projen.SettingsPypiKeyringProvider.SUBPROCESS">SUBPROCESS</a></code> | subprocess. |

---

##### `DISABLED` <a name="DISABLED" id="mise-projen.SettingsPypiKeyringProvider.DISABLED"></a>

disabled.

---


##### `SUBPROCESS` <a name="SUBPROCESS" id="mise-projen.SettingsPypiKeyringProvider.SUBPROCESS"></a>

subprocess.

---


### SettingsShimsUntrustedConfig <a name="SettingsShimsUntrustedConfig" id="mise-projen.SettingsShimsUntrustedConfig"></a>

What a shim does when it cannot load a config because it is not trusted: `error` or `skip`.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsShimsUntrustedConfig.ERROR">ERROR</a></code> | error. |
| <code><a href="#mise-projen.SettingsShimsUntrustedConfig.SKIP">SKIP</a></code> | skip. |

---

##### `ERROR` <a name="ERROR" id="mise-projen.SettingsShimsUntrustedConfig.ERROR"></a>

error.

---


##### `SKIP` <a name="SKIP" id="mise-projen.SettingsShimsUntrustedConfig.SKIP"></a>

skip.

---


### SettingsStatusMissingTools <a name="SettingsStatusMissingTools" id="mise-projen.SettingsStatusMissingTools"></a>

When to warn that tools requested by config are not installed.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsStatusMissingTools.NEVER">NEVER</a></code> | never. |
| <code><a href="#mise-projen.SettingsStatusMissingTools.IF_UNDERSCORE_OTHER_UNDERSCORE_VERSIONS_UNDERSCORE_INSTALLED">IF_UNDERSCORE_OTHER_UNDERSCORE_VERSIONS_UNDERSCORE_INSTALLED</a></code> | if_other_versions_installed. |
| <code><a href="#mise-projen.SettingsStatusMissingTools.ALWAYS">ALWAYS</a></code> | always. |

---

##### `NEVER` <a name="NEVER" id="mise-projen.SettingsStatusMissingTools.NEVER"></a>

never.

---


##### `IF_UNDERSCORE_OTHER_UNDERSCORE_VERSIONS_UNDERSCORE_INSTALLED` <a name="IF_UNDERSCORE_OTHER_UNDERSCORE_VERSIONS_UNDERSCORE_INSTALLED" id="mise-projen.SettingsStatusMissingTools.IF_UNDERSCORE_OTHER_UNDERSCORE_VERSIONS_UNDERSCORE_INSTALLED"></a>

if_other_versions_installed.

---


##### `ALWAYS` <a name="ALWAYS" id="mise-projen.SettingsStatusMissingTools.ALWAYS"></a>

always.

---


### SettingsSystemDeps <a name="SettingsSystemDeps" id="mise-projen.SettingsSystemDeps"></a>

What mise does when a plugin's declared system dependencies are missing before it installs a tool.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsSystemDeps.PROMPT">PROMPT</a></code> | prompt. |
| <code><a href="#mise-projen.SettingsSystemDeps.AUTO">AUTO</a></code> | auto. |
| <code><a href="#mise-projen.SettingsSystemDeps.WARN">WARN</a></code> | warn. |
| <code><a href="#mise-projen.SettingsSystemDeps.IGNORE">IGNORE</a></code> | ignore. |

---

##### `PROMPT` <a name="PROMPT" id="mise-projen.SettingsSystemDeps.PROMPT"></a>

prompt.

---


##### `AUTO` <a name="AUTO" id="mise-projen.SettingsSystemDeps.AUTO"></a>

auto.

---


##### `WARN` <a name="WARN" id="mise-projen.SettingsSystemDeps.WARN"></a>

warn.

---


##### `IGNORE` <a name="IGNORE" id="mise-projen.SettingsSystemDeps.IGNORE"></a>

ignore.

---


### SettingsSystemPackagesOstree <a name="SettingsSystemPackagesOstree" id="mise-projen.SettingsSystemPackagesOstree"></a>

What mise does with `dnf:` packages on an image-based Fedora host such as Silverblue or Bazzite.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsSystemPackagesOstree.ERROR">ERROR</a></code> | error. |
| <code><a href="#mise-projen.SettingsSystemPackagesOstree.LAYER">LAYER</a></code> | layer. |

---

##### `ERROR` <a name="ERROR" id="mise-projen.SettingsSystemPackagesOstree.ERROR"></a>

error.

---


##### `LAYER` <a name="LAYER" id="mise-projen.SettingsSystemPackagesOstree.LAYER"></a>

layer.

---


### SettingsTaskCacheRemoteMode <a name="SettingsTaskCacheRemoteMode" id="mise-projen.SettingsTaskCacheRemoteMode"></a>

[experimental] How mise uses the remote task cache server.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsTaskCacheRemoteMode.READ_HYPHEN_WRITE">READ_HYPHEN_WRITE</a></code> | read-write. |
| <code><a href="#mise-projen.SettingsTaskCacheRemoteMode.READ_HYPHEN_ONLY">READ_HYPHEN_ONLY</a></code> | read-only. |
| <code><a href="#mise-projen.SettingsTaskCacheRemoteMode.WRITE_HYPHEN_ONLY">WRITE_HYPHEN_ONLY</a></code> | write-only. |

---

##### `READ_HYPHEN_WRITE` <a name="READ_HYPHEN_WRITE" id="mise-projen.SettingsTaskCacheRemoteMode.READ_HYPHEN_WRITE"></a>

read-write.

---


##### `READ_HYPHEN_ONLY` <a name="READ_HYPHEN_ONLY" id="mise-projen.SettingsTaskCacheRemoteMode.READ_HYPHEN_ONLY"></a>

read-only.

---


##### `WRITE_HYPHEN_ONLY` <a name="WRITE_HYPHEN_ONLY" id="mise-projen.SettingsTaskCacheRemoteMode.WRITE_HYPHEN_ONLY"></a>

write-only.

---


### SettingsTaskOutput <a name="SettingsTaskOutput" id="mise-projen.SettingsTaskOutput"></a>

Default output style for `mise run`.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsTaskOutput.PREFIX">PREFIX</a></code> | prefix. |
| <code><a href="#mise-projen.SettingsTaskOutput.INTERLEAVE">INTERLEAVE</a></code> | interleave. |
| <code><a href="#mise-projen.SettingsTaskOutput.KEEP_HYPHEN_ORDER">KEEP_HYPHEN_ORDER</a></code> | keep-order. |
| <code><a href="#mise-projen.SettingsTaskOutput.REPLACING">REPLACING</a></code> | replacing. |
| <code><a href="#mise-projen.SettingsTaskOutput.SUMMARY">SUMMARY</a></code> | summary. |
| <code><a href="#mise-projen.SettingsTaskOutput.TIMED">TIMED</a></code> | timed. |
| <code><a href="#mise-projen.SettingsTaskOutput.QUIET">QUIET</a></code> | quiet. |
| <code><a href="#mise-projen.SettingsTaskOutput.SILENT">SILENT</a></code> | silent. |

---

##### `PREFIX` <a name="PREFIX" id="mise-projen.SettingsTaskOutput.PREFIX"></a>

prefix.

---


##### `INTERLEAVE` <a name="INTERLEAVE" id="mise-projen.SettingsTaskOutput.INTERLEAVE"></a>

interleave.

---


##### `KEEP_HYPHEN_ORDER` <a name="KEEP_HYPHEN_ORDER" id="mise-projen.SettingsTaskOutput.KEEP_HYPHEN_ORDER"></a>

keep-order.

---


##### `REPLACING` <a name="REPLACING" id="mise-projen.SettingsTaskOutput.REPLACING"></a>

replacing.

---


##### `SUMMARY` <a name="SUMMARY" id="mise-projen.SettingsTaskOutput.SUMMARY"></a>

summary.

---


##### `TIMED` <a name="TIMED" id="mise-projen.SettingsTaskOutput.TIMED"></a>

timed.

---


##### `QUIET` <a name="QUIET" id="mise-projen.SettingsTaskOutput.QUIET"></a>

quiet.

---


##### `SILENT` <a name="SILENT" id="mise-projen.SettingsTaskOutput.SILENT"></a>

silent.

---


### SettingsUpgradePrForge <a name="SettingsUpgradePrForge" id="mise-projen.SettingsUpgradePrForge"></a>

[experimental] Kind of server that `mise upgrade --pr` opens pull requests on, when it is a self-hosted one.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsUpgradePrForge.GITHUB">GITHUB</a></code> | github. |
| <code><a href="#mise-projen.SettingsUpgradePrForge.GITLAB">GITLAB</a></code> | gitlab. |
| <code><a href="#mise-projen.SettingsUpgradePrForge.FORGEJO">FORGEJO</a></code> | forgejo. |

---

##### `GITHUB` <a name="GITHUB" id="mise-projen.SettingsUpgradePrForge.GITHUB"></a>

github.

---


##### `GITLAB` <a name="GITLAB" id="mise-projen.SettingsUpgradePrForge.GITLAB"></a>

gitlab.

---


##### `FORGEJO` <a name="FORGEJO" id="mise-projen.SettingsUpgradePrForge.FORGEJO"></a>

forgejo.

---


### SettingsWindowsShimMode <a name="SettingsWindowsShimMode" id="mise-projen.SettingsWindowsShimMode"></a>

How mise creates shims on Windows.

#### Members <a name="Members" id="Members"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#mise-projen.SettingsWindowsShimMode.EXE">EXE</a></code> | exe. |
| <code><a href="#mise-projen.SettingsWindowsShimMode.FILE">FILE</a></code> | file. |
| <code><a href="#mise-projen.SettingsWindowsShimMode.HARDLINK">HARDLINK</a></code> | hardlink. |
| <code><a href="#mise-projen.SettingsWindowsShimMode.SYMLINK">SYMLINK</a></code> | symlink. |

---

##### `EXE` <a name="EXE" id="mise-projen.SettingsWindowsShimMode.EXE"></a>

exe.

---


##### `FILE` <a name="FILE" id="mise-projen.SettingsWindowsShimMode.FILE"></a>

file.

---


##### `HARDLINK` <a name="HARDLINK" id="mise-projen.SettingsWindowsShimMode.HARDLINK"></a>

hardlink.

---


##### `SYMLINK` <a name="SYMLINK" id="mise-projen.SettingsWindowsShimMode.SYMLINK"></a>

symlink.

---

