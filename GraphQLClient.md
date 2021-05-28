[Terra GQL](./HOME.md)

# Class: GraphQLClient

## Table of contents

### Constructors

- [constructor](graphqlclient.md#constructor)

### Properties

- [BearerToken](graphqlclient.md#bearertoken)

### Accessors

- [CurrentUser](graphqlclient.md#currentuser)
- [IsAuthenticated](graphqlclient.md#isauthenticated)
- [Token](graphqlclient.md#token)

### Methods

- [Authenticate](graphqlclient.md#authenticate)
- [CreateCharacter](graphqlclient.md#createcharacter)
- [GetCharacterById](graphqlclient.md#getcharacterbyid)
- [GetCharacters](graphqlclient.md#getcharacters)
- [GetCharactersForCurrentUser](graphqlclient.md#getcharactersforcurrentuser)
- [GetCharactersForUser](graphqlclient.md#getcharactersforuser)
- [GetCluster](graphqlclient.md#getcluster)
- [GetClusters](graphqlclient.md#getclusters)
- [GetFaith](graphqlclient.md#getfaith)
- [GetFaiths](graphqlclient.md#getfaiths)
- [GetFeature](graphqlclient.md#getfeature)
- [GetFeatures](graphqlclient.md#getfeatures)
- [GetProfession](graphqlclient.md#getprofession)
- [GetProfessions](graphqlclient.md#getprofessions)
- [GetSpecies](graphqlclient.md#getspecies)
- [Logout](graphqlclient.md#logout)
- [RefreshCurrentUser](graphqlclient.md#refreshcurrentuser)

## Constructors

### constructor

\+ **new GraphQLClient**(`endpoint?`: *string*, `authToken?`: *string* \| () => *string*): [*GraphQLClient*](graphqlclient.md)

Creates a GraphQL client.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `endpoint` | *string* | "http://localhost:8080/graphql" | The URI to which to connect. |
| `authToken` | *string* \| () => *string* | null | - |

**Returns:** [*GraphQLClient*](graphqlclient.md)

Defined in: [index.ts:35](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L35)

## Properties

### BearerToken

• **BearerToken**: *string*= ""

Defined in: [index.ts:35](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L35)

## Accessors

### CurrentUser

• get **CurrentUser**(): *any*

**Returns:** *any*

Defined in: [index.ts:79](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L79)

___

### IsAuthenticated

• get **IsAuthenticated**(): *boolean*

**Returns:** *boolean*

Defined in: [index.ts:83](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L83)

___

### Token

• get **Token**(): *string*

Authorization bearer token

**Returns:** *string*

Defined in: [index.ts:88](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L88)

• set **Token**(`val`: *string*): *void*

Authorization bearer token

#### Parameters

| Name | Type |
| :------ | :------ |
| `val` | *string* |

**Returns:** *void*

Defined in: [index.ts:92](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L92)

## Methods

### Authenticate

▸ **Authenticate**(`username`: *string*, `password`: *string*): *Promise*<boolean\>

Authenticates against the server, storing an authentication token and our current user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `username` | *string* |
| `password` | *string* |

**Returns:** *Promise*<boolean\>

Defined in: [index.ts:105](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L105)

___

### CreateCharacter

▸ **CreateCharacter**(`data`: { `Description?`: *string* ; `FPPs`: { `id`: *string* ; `quantity`: *number*  }[] ; `Faith?`: *string* ; `Features`: *string*[] ; `Name`: *string* ; `Profession`: *string* ; `Species`: *string*  }, `Items?`: { `id`: *string* ; `quantity`: *number*  }[]): *Promise*<string\>

Create a character

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | *object* |
| `data.Description?` | *string* |
| `data.FPPs` | { `id`: *string* ; `quantity`: *number*  }[] |
| `data.Faith?` | *string* |
| `data.Features` | *string*[] |
| `data.Name` | *string* |
| `data.Profession` | *string* |
| `data.Species` | *string* |
| `Items?` | { `id`: *string* ; `quantity`: *number*  }[] |

**Returns:** *Promise*<string\>

Defined in: [index.ts:328](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L328)

___

### GetCharacterById

▸ **GetCharacterById**(`id`: *string*): *Promise*<Character\>

Retrieves a character by ID.

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | *string* |

**Returns:** *Promise*<Character\>

Defined in: [index.ts:279](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L279)

___

### GetCharacters

▸ **GetCharacters**(`filter`: *any*): *Promise*<Character[]\>

Retrieves characters by filter criteria

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter` | *any* |

**Returns:** *Promise*<Character[]\>

Defined in: [index.ts:291](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L291)

___

### GetCharactersForCurrentUser

▸ **GetCharactersForCurrentUser**(): *Promise*<Character[]\>

**Returns:** *Promise*<Character[]\>

Defined in: [index.ts:314](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L314)

___

### GetCharactersForUser

▸ **GetCharactersForUser**(`user`: *string*): *Promise*<Character[]\>

Retrieves all characters for a given user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `user` | *string* |

**Returns:** *Promise*<Character[]\>

Defined in: [index.ts:303](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L303)

___

### GetCluster

▸ **GetCluster**(`criterion`: *string*): *Promise*<any\>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `criterion` | *string* | Either the name or ID of a cluster to retrieve |

**Returns:** *Promise*<any\>

Defined in: [index.ts:132](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L132)

___

### GetClusters

▸ **GetClusters**(`filter?`: *any*): *Promise*<any\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `filter` | *any* | null |

**Returns:** *Promise*<any\>

Defined in: [index.ts:190](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L190)

___

### GetFaith

▸ **GetFaith**(`criterion`: *string*): *Promise*<any\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `criterion` | *string* |

**Returns:** *Promise*<any\>

Defined in: [index.ts:209](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L209)

___

### GetFaiths

▸ **GetFaiths**(`filter?`: *any*): *Promise*<any\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter?` | *any* |

**Returns:** *Promise*<any\>

Defined in: [index.ts:230](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L230)

___

### GetFeature

▸ **GetFeature**(`criterion`: *string*): *Promise*<Feature\>

Retrieves a feature by a given name or id

#### Parameters

| Name | Type |
| :------ | :------ |
| `criterion` | *string* |

**Returns:** *Promise*<Feature\>

Promise<Feature>

Defined in: [index.ts:153](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L153)

___

### GetFeatures

▸ **GetFeatures**(`filter?`: *any*): *Promise*<Feature[]\>

Retrieves a list of features that match a given filter

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `filter` | *any* | null |

**Returns:** *Promise*<Feature[]\>

Promise<Feature[]>

Defined in: [index.ts:174](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L174)

___

### GetProfession

▸ **GetProfession**(`criterion`: *string*): *Promise*<any\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `criterion` | *string* |

**Returns:** *Promise*<any\>

Defined in: [index.ts:246](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L246)

___

### GetProfessions

▸ **GetProfessions**(`filter?`: *any*): *Promise*<any\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter?` | *any* |

**Returns:** *Promise*<any\>

Defined in: [index.ts:267](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L267)

___

### GetSpecies

▸ **GetSpecies**(`filter?`: *string* \| *object*): *Promise*<any\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter?` | *string* \| *object* |

**Returns:** *Promise*<any\>

Defined in: [index.ts:354](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L354)

___

### Logout

▸ **Logout**(): *Promise*<any\>

**Returns:** *Promise*<any\>

Defined in: [index.ts:379](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L379)

___

### RefreshCurrentUser

▸ **RefreshCurrentUser**(): *Promise*<any\>

Queries the server for our current user, caching the results.

**Returns:** *Promise*<any\>

Defined in: [index.ts:389](https://github.com/Unarekin/Terra-GQL/blob/84b7369/src/index.ts#L389)
