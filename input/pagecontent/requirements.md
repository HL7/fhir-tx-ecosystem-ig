### Requirements

This document describes the requirements for all servers that are part of the [HL7 terminology ecosystem](ecosystem.html).
Note that systems do not need to conform to these requirements to be described as 'FHIR Terminology servers',
but they do need to conform to these requirements to be part of the ecosystem.

#### How to read this page

Every requirement on this page is enforced by one or more of the [test cases](testcases.html), and the
test cases are the definitive statement of what the requirement means: where this page and a test case
disagree, that is a defect in one of them, and should be reported. Each section names the test suites
that cover it, so that an implementer can go from a rule to the tests that check it.

Most requirements apply to every server. Some apply only to a server that supports a particular code
system or a particular feature, and those are stated conditionally - "if a server supports X, then it
SHALL ...". In the test cases these conditional requirements are gated by a **mode**: a test gated on a
mode you do not pass to the runner does not run, and does not count as either a pass or a failure. So
a server declares which of these sections apply to it by which modes it asks to be tested in. See
[Modes](testcases.html#modes).

The test cases are written in R5 but run against R4 servers as well, with the runner converting
requests and responses on the fly. Where a requirement takes a different form in R4, it says so, and
[R4 and the Test Cases](r4.html) has the detail.

### General Requirements

#### FHIR Version

A server speaks one version of FHIR, and the test runner discovers which:

* §The server SHALL either support the `$versions` operation at the root, or return a `CapabilityStatement` from `/metadata` that populates `CapabilityStatement.fhirVersion`§. A server that does neither cannot be tested, and cannot be registered
* §The server SHALL support either R4 or R5§. Other versions are not supported by the ecosystem
* §The server SHALL be consistent: the version it reports is the version in which it will accept requests and return responses§

#### HTTP and Errors

*(covered throughout; the `http-code` property on a test case says what is expected)*

* §The server SHALL support the JSON format (`application/fhir+json`)§. XML is not required
* §The server SHALL accept operation parameters as a `Parameters` resource POSTed to the operation endpoint§. GET forms are used in places by clients but are not required by the ecosystem
* §The server SHALL return HTTP 200 when the operation completed§ - including when the answer is a
  negative one. A `$validate-code` that finds the code invalid is a successful operation, and returns
  200 with `result = false`
* §The server SHALL return a 4xx status with an `OperationOutcome` when it could not carry out the operation at all§:
  the value set could not be resolved, the request was malformed, the code system
  is unknown to a `$subsumes` call, the expansion is too costly. The test cases state the expected
  status as `4xx` rather than a specific code, so any 4xx is accepted
* §The server SHALL NOT return a 5xx status for any of the test cases§. A 5xx means the server broke

#### Issues and Messages

Every error, warning and comment the server produces is carried as an `OperationOutcome.issue`, either
in a returned `OperationOutcome` or in the `issues` parameter of an operation response. For all of them:

* §Each issue SHALL have `severity`, `code`, `details.coding`, and `details.text`§
* §`details.coding` SHALL include a coding from `http://hl7.org/fhir/tools/CodeSystem/tx-issue-type`§.
  This is what lets a validator process the issue correctly, and it matters more than `issue.code`,
  for which more than one value is often accepted
* §Issues that relate to a particular part of the request SHALL carry `expression` naming it§, so that
  a validator can locate the issue in the resource being validated
* §`diagnostics` MAY be populated§; the test cases ignore it
* The exact wording of a message is not fixed. The test cases match some messages by fragments, and a
  server may supply its own wording for the rest through an externals file - see
  [Test Output](testcases.html#test-output). What is fixed is the severity, the issue type, and the
  facts the message has to name (typically the code and the code system)
* §Servers MAY populate the `http://hl7.org/fhir/StructureDefinition/operationoutcome-message-id` extension§
  with the server's own identifier for the message. Only tx.fhir.org is required to, but other servers are 
  strongly encouraged to, since this is how users filter the messages 

#### Defending the Server

A server in the ecosystem is exposed to requests it did not write, from clients it does not control, so
it has to be able to say no. *(suites: `big`, `regex-bad`)*

* §Where an expansion would be larger than the server is prepared to produce, the server SHALL return a 4xx with an issue whose `tx-issue-type` is `too-costly`§.
  What the limit is, and how it is calculated, is up to the server; that there is a limit, and that exceeding it produces this answer, is not
* §Where a value set's imports are circular, the server SHALL detect it and return a 4xx with an issue whose `tx-issue-type` is `vs-invalid`§, rather than crashing with some looping error (note: servers that can process some kinds of circular definitions and return a correct result may do so )
* §Where a regex filter is capable of catastrophic backtracking, the server SHALL either evaluate it safely and return the right answer, or refuse the request with an error. Servers SHALL NOT hang§. Both answers pass the tests

### Metadata

*(suite: `metadata`)*

#### $versions

* §The server SHOULD support `$versions` at the root, returning the FHIR versions it supports§. It is the
  first thing the test runner asks for, and it is the only way for a server that speaks more than one
  version of FHIR to say so
* §If the server supports `$versions`, Servers SHALL declare it in `CapabilityStatement.rest.operation`§

#### CapabilityStatement

* §Server SHALL return a CapabilityStatement from `{root}/metadata`§
* §Servers SHALL populate `url`, `version`, `name`, `title`, `status` (`active`), `date`, and `kind` (`instance`)§
* §Servers SHALL populate `software.name`, `software.version` and `software.releaseDate`. The `name` is what the test runner uses to identify the server in its output§
* §Servers SHALL populate `fhirVersion`, and `rest[mode = server].security.service`§
* §Servers SHALL include `application/fhir+json` in `format`§
* §Servers SHALL include a `CapabilityStatement.instantiates` value of `http://hl7.org/fhir/CapabilityStatement/terminology-server`§
* §Servers SHALL declare, under `rest.resource` for `CodeSystem`, the operations `lookup`, `subsumes` and `validate-code`§
* §Servers SHALL declare, under `rest.resource` for `ValueSet`, the `read` and `search-type` interactions and the operations `expand` and `validate-code`§
* §Where the server supports the [caching protocol](#caching), Servers SHALL declare the `cache-control` operation at the **system** level in `rest.operation`§. This declaration is the only way a client discovers that the protocol is available
* §Servers SHALL carry a [feature extension](http://hl7.org/fhir/uv/application-feature/StructureDefinition/feature) for `CodeSystemAsParameter`, saying whether the server accepts CodeSystem resources in the `tx-resource` parameter. The feature SHALL be present; its value may be `true` or `false`§
* §Servers SHALL carry a feature extension reporting the version of the test cases the server passes§. A server may update this after release if it comes to pass a later version, but is not required to

#### TerminologyCapabilities

* §The server SHALL return a TerminologyCapabilities from `{root}/metadata?mode=terminology`§
* §Servers SHALL populate `version`, `name`, `title`, `status` and `date`§
* §Servers SHALL list every code system it supports in `TerminologyCapabilities.codeSystem.uri`, with the versions in `codeSystem.version.code`. Code systems SHALL be listed here whether or not they are available through `/CodeSystem` search§ - this list, not the `/CodeSystem` endpoint, is what the ecosystem uses to decide whether to send a request to a server
* §Servers SHALL list, in `expansion.parameter`, at least the parameters `activeOnly`, `check-system-version`, `count`, `displayLanguage`, `excludeNested`, `force-system-version`, `includeDefinition`, `includeDesignations`, `offset`, `property`, `system-version` and `tx-resource`§
* §Servers SHOULD also list any of the optional parameters it supports there, in particular `default-valueset-version`§. Note that caching is **not** declared here: `cache-id` is no longer an expansion parameter, and support for caching is declared by the `$cache-control` operation in the CapabilityStatement - see [Caching](#caching)

### Content

#### Supporting CodeSystems

A '<code>supported</code>' CodeSystem is any code system that the server supports correctly for calls to `$expand`, `$validate-code`, and `$lookup`.
A '<code>pre-defined</code>' CodeSystem is any value set that the server makes available through the `/CodeSystem` endpoint.

There are two kinds of servers that are made available to the ecosystem: general purpose terminology servers that support 
arbitrary CodeSystem resources, and servers that are code system specific - they only support one code system (or a select
short list of CodeSystems). 

Servers are encouraged to make all the code systems that they support available on the `/CodeSystem` endpoint (search/read) but 
they do not have to, and code systems such as SNOMED CT and LOINC often are not. But they must be listed in the 
TerminologyCapabilities statement so that the ecosystem knows which code systems the server supports.

* §The TerminologyCapabilities SHALL list all the predefined code systems that the server supports in `TerminologyCapabilities.codeSystem.uri`, and all the versions in `TerminologyCapabilities.codeSystem.version.code`, and only those: a code system (version) is supported if the server can perform `$validate-code` on it. Code systems SHALL be listed here whether or not they are available through code system search §
  * The ecosystem treats a code system (version) listed here as supported, whatever `TerminologyCapabilities.codeSystem.content` says. So a server that has only a stub CodeSystem resource (`content = not-present`) for a code system it supports some other way lists it, and a server SHALL NOT list code systems it has only as `not-present`, `example` or `supplement` CodeSystem resources
  * Reporting `TerminologyCapabilities.codeSystem.content` is optional. If it is reported, it is only used to prefer a server with the whole code system (`complete`) over one with a `fragment`
* §The server SHOULD make all the code systems it supports available through the `/CodeSystem` endpoint for search and read operations§
* §The server SHALL support the ```url``` and ```version``` search parameters§

Note that it's the bigger code systems such as SNOMED CT and LOINC that might not be available through `/CodeSystem`. Also note that the 
terminology ecosystem does not make use of any search parameters

* A server does not *have to* make all the code systems it supports available at `/CodeSystem`
* §CodeSystems available at `/CodeSystem` MAY have `content = not-present`§; the tools will not consider this when choosing whether to try using the code system (uses `TerminologyCapabilities.codeSystem.uri`: see above)

Servers are encouraged to ensure that all code systems conform to the ShareableCodeSystem Profile found in the [CRMI specification](https://build.fhir.org/ig/HL7/crmi-ig/), but this is not a technical requirement for being part of the ecosystem.

* §Servers SHOULD generally allow multiple resources for the same canonical URL with different Resource.version§, but this is subject to business rules on the server 
* Servers do not need to support update/create, and the ecosystem never makes use of these interactions.

It's up to the server how to manage what content they support and implement. §Servers can choose to support  `update`/`create` if they want, though it SHOULD only do so for authenticated clients§. `update` and `create` are not tested as part of the ecosystem.

* §Servers SHALL ensure that they only send correct results for the code systems for which they is registered as 'authoritative'§ (e.g., not allow not appropriately authorised users to change the results by posting resources)

* §All predefined code systems SHALL have a web representation that is appropriate for a human to look at§ (see below)

#### Passing CodeSystem resources in requests 

Terminology servers can choose to accept CodeSystems in the [tx-resource parameter](https://jira.hl7.org/browse/FHIR-33944). 
§General purpose servers SHALL accept CodeSystems (and are required to do this to pass the general tests)§.

* §Servers SHALL indicate their support or not for passing CodeSystem resources in the tx-resource parameter using the `CodeSystemAsParameter` feature in the CapabilityStatement§ (see above)

* §Terminology servers SHALL support passing CodeSystem supplements, particularly language packs§. Servers that don't support 
language packs should only choose not to support language packs when there is governance over the use of language translations,
and only by negotiation with the terminology ecosystem managers (see also notes below)

* §Servers SHALL support global language packs, including as tx-resource parameters, except where CodeSystems do not allow this§ (ICD-11, for instance, allows explicit language packs, but not global language packs)

* A global language pack is a language pack - a supplement marked with the
    [codesystem-supplement-type](http://hl7.org/fhir/StructureDefinition/codesystem-supplement-type) extension, with the
    value `lang-pack` - that is also marked with the
    [codesystem-supplement-global](http://hl7.org/fhir/StructureDefinition/codesystem-supplement-global) extension, with
    the value `true`. A language pack without it is not global. (`codesystem-supplement-global` can also mark an
    `extension-codes` supplement as global)
  * §A server SHALL use a global language pack - passed in tx-resource, or loaded on the server - for the code system it
    supplements, whether or not the request or the value set refers to it§. It only applies to the code system (and
    versions) it supplements
  * §A server SHALL report a global language pack as a `used-supplement` in `$lookup` and `$expand` when it contributes
    a display or a designation§ unless the global language pack is defined privately by the server as part of supporting the code system
  * §Any other supplement SHALL only be used when it is referenced§ (by `useSupplement`, or the
    [valueset-supplement](http://hl7.org/fhir/StructureDefinition/valueset-supplement) extension) - passing it in
    tx-resource is not enough *(suite: `global-lang-pack`)*
  * §A supplement a value set asks for (with the `valueset-supplement` extension, or `useSupplement` in a
    [valueset-expansion-parameter](http://hl7.org/fhir/StructureDefinition/valueset-expansion-parameter)
    extension on its compose) SHALL apply to that value set and to the value sets it imports, and SHALL NOT
    apply to a value set that imports it§: the importing value set's own includes of the code system don't
    get it. §A supplement the request asks for (`useSupplement`) SHALL apply to the value set and every value
    set it imports§. §So for a code that is in a value set only through an import that asks for a supplement,
    a display only the supplement has SHALL be valid in `$validate-code`§, as `$expand` of the value set
    shows that display *(suite: `supplement-scope`)*

* A code system can reserve code spaces for users to define their own codes in, with the
  [codesystem-reservedCodeSpace](http://hl7.org/fhir/StructureDefinition/codesystem-reservedCodeSpace) extension, whose `reservedCodeSpace`
  is a regular expression that a code must match in full, and whose `default-display` is the display of a code in the
  space that nothing defines (`User-assigned` if it doesn't give one). An `extension-codes` supplement
  ([codesystem-supplement-type](http://hl7.org/fhir/StructureDefinition/codesystem-supplement-type)) defines codes in
  a reserved code space, with their displays
  * A code in a reserved code space is a valid code in the code system, whether or not anything in scope defines it.
    When nothing does, its display is the code space's default display, which is a placeholder: another display is
    not an error or a warning
  * §A global `extension-codes` supplement (marked with `codesystem-supplement-global` = `true`) SHALL be used with the code
    system it supplements whether or not it is referenced, as if the code system defined its codes: its display is the
    code's display, and a different display is an error (a warning with `lenient-display-validation`)§
  * §An `extension-codes` supplement that is not global SHALL only be used when it is referenced. Its display is then the
    code's display, but not the only correct one: a different display is a warning§
  * §The codes an `extension-codes` supplement defines SHALL only be in an expansion when they are listed in the value set
    (`compose.include.concept`), not when it includes all of the code system§
  * §An expansion of a value set that includes all of a code system with reserved code spaces - whether or not any
    supplements are in play - SHALL be marked as unclosed (`valueset-unclosed`), since codes in the reserved code
    spaces are members of the value set (`$validate-code` accepts them) that the expansion can't list§
  * §A code in a reserved code space that a value set lists (`compose.include.concept`) is a member of it: it is in the
    expansion, and `$validate-code` accepts it. A filter never selects a code in a reserved code space - not even a
    `concept in` or `code in` filter that lists it - since such codes have no hierarchy or properties: it SHALL not be in the
    expansion, `$validate-code` rejects it, and the filter does not make the expansion unclosed§
  * An `extension-codes` supplement that gives a display to a code outside the reserved code space - one the code
    system defines - acts as a language pack does for that code *(suites: `extension-codes`, and
    `extension-codes-3166` for ISO 3166's user-assigned codes)*
  * For a code system whose codes include a grammar - ICF's qualified codes, or SNOMED CT's post-coordinated
    expressions - an `extension-codes` supplement can give human displays to codes the grammar makes. Its display is
    then the code's display, as above, but the display the grammar generates stays a valid display *(suites:
    `icf-ec`, `sct-ec`)*


* §Servers intended to be used as the primary server for the validator and IG publisher SHALL accept CodeSystems in the 
  [tx-resource parameter](https://jira.hl7.org/browse/FHIR-33944)§. (e.g. this rule does not apply servers registered with the ecosystem, but for when they are used as the master server directly)

#### Code system Functionality

Servers are required to support code system supplements. Specifically, this means:

* §Servers SHALL not ignore supplements, though they MAY choose to return errors rather than process them correctly§

Where a server makes [language specific authoritative claims](ecosystem.html#language-specific-claims) in the ecosystem registration (the `languages` property):

* §The server SHALL host the content of the claimed code systems (`complete` or `fragment`), not just the supplements§ - it will receive the whole operation, not just the language-specific part
* §The server SHALL support each claimed language for the code systems claimed under it: `$expand`, `$validate-code`, and `$lookup` SHALL return correct displays and designations in that language (typically via loaded supplements)§. This is verified by the language routing test cases, not by the coordination server

Servers are required to support the following properties in the CodeSystem resource:

* §`CodeSystem.caseSensitive` SHALL be supported: validation SHALL correctly check case§. §In the case of non-case sensitive code systems, expansions SHOULD just contain the code as defined§ (in the code system or the value set enumeration), and not all the case variants that could be generated. *(suite: `case`)*

* `CodeSystem.valueSet`. Clients can use this to determine the server's value set for 'the entire code system'

* `CodeSystem.hierarchyMeaning`. §If the code system defines a hierarchy, both `$expand` and `$validate` SHALL correctly handle the hierarchy when interpreting filters and validating codes§

* `CodeSystem.compositional`. §A server SHALL not accept compositional grammars for codes unless the CodeSystem is marked as Compositional§. §Servers that do not know the grammar for a CodeSystem that is marked as compositional SHALL note this in validation errors for the CodeSystem§

* `CodeSystem.versionNeeded`. §If a CodeSystem says that version is needed, the `$validate-code` operation SHALL check that version is populated, and return an error if it's not§

* `CodeSystem.content`. §Servers SHALL not process `$expand` or `$validate-code` requests on CodeSystems that have `content = not-present` or `example`§. §Servers SHALL reflect `content = fragment` in an error message if the code is not valid against a fragment. Specifically, where the code system is a fragment, a code that is *not* found SHALL NOT be reported as invalid: the answer is that the server cannot tell, and the message SHALL say that the code system is a fragment§ *(suite: `fragment`)*

* `CodeSystem.supplements`. §Servers SHALL not mistake supplements and code systems for each other§.

#### Concept Properties

§A number of concept properties defined at
[concept-properties](http://hl7.org/fhir/concept-properties) change how a concept behaves, and a server
SHALL honour them§. The rule for recognising them is the same in each case, and is tested in detail for
`notSelectable` *(suite: `notSelectable`)*:

* §Where the CodeSystem declares the property with the canonical `uri` from `concept-properties`, the
  server SHALL recognise it **whatever local `code` the code system gave it**§
* §Where the CodeSystem declares no property definition at all, the server SHALL recognise the property
  by its standard code§
* §Where the CodeSystem declares the property with a *different* `uri`, it is a different property, and
  the server SHALL NOT treat it as the standard one§

The properties that matter to the ecosystem are `status`, `inactive`, `deprecated`, `notSelectable`,
`definition`, `parent` and `child`. See
[Inactive, Deprecated and Not-Selectable Codes](#inactive-deprecated-and-not-selectable-codes) for what
the first four mean.

#### Supporting Value Sets 

A '<code>supported</code>' value set is any value set that can be used in `$expand` or `$validate-code` operations, including value sets imported into other value sets, and including implicit value sets. A '<code>pre-defined</code>' value set is any value set that the server makes available through the `/ValueSet` endpoint.

All servers are required to fully support value sets as defined in this document (per below). 

* §The server SHALL make all the predefined value sets it supports available through the `/ValueSet` endpoints for search and read operations§
* §The server SHALL support the ```url``` and ```version``` search parameters§
* §The server SHALL support the `_summary` search parameter§

Servers are encouraged to ensure that all value sets conform to the ShareableValueSet Profile found in the [CRMI specification](https://build.fhir.org/ig/HL7/crmi-ig/), but this is not a technical requirement for being part of the ecosystem.

* §Servers SHOULD generally allow multiple resources for the same canonical URL with different Resource.version, but this is subject to business rules on the server§
* Servers do not need to support update/create, and the ecosystem never makes use of these interactions, nor does it test them.

It's up to the server how to manage what content they support and implement. §Servers can choose to support update/create if they want, though it SHOULD only do so for authenticated clients§. 

* §All predefined value sets SHALL have a web representation that is appropriate for a human to look at§ (see below)

##### Passing ValueSet resources in requests 

* §Servers SHALL accept ValueSets passed in the [tx-resource parameter](https://jira.hl7.org/browse/FHIR-33944) to both `$expand` and `$validate-code` operations§.
* §Servers SHALL use these value sets when resolving imports in other ValueSet resources§
* §Servers SHALL indicate their support for passing ValueSet resources in the tx-resource parameter in `TerminologyCapabilities.expansion.parameter`§

##### ValueSet functionality 

* §Servers SHALL support `ValueSet.compose`§
* §Servers SHALL support `ValueSet.compose.include` and `ValueSet.compose.exclude`§ 
* §Servers SHALL support imported value sets§ (for both include and exclude)
* §Servers SHALL support extensionally defined value sets§ (by enumerating codes in ValueSet.compose.in|exclude.concept)
* §Servers SHALL support intensionally defined value sets§ (using filters)
* §Servers SHALL support all the filters defined in the base specification for all code systems§
* §Servers SHALL return an error if a ValueSet uses a filter they do not understand§
* §Servers SHALL only return an existing expansion if it is the correct expansion for the definition of the value set§
* A value set that imports itself, directly or through other value sets, is an error. A value set that is imported
  more than once by different routes (two imported value sets that both import a third) is not
  *(suites: `big`, `simple-cases`)*

The ecosystem makes no rules - at this time - about the handling of value sets that have an expansion with no definition.

##### Contained resources

* §Servers SHALL support value sets that contain value sets, and SHALL resolve a reference of the form `#id` in
  `compose.include.valueSet` or `compose.exclude.valueSet` to the contained value set with that id§. As FHIR requires,
  a `#id` reference is resolved against the `contained` resources of the containing resource, so a contained value
  set can import another value set contained in the same resource *(suites: `simple-cases`, `validation`, `exclude`)*
* That is the only use of contained resources that servers are required to support. Servers are not required to support
  a contained CodeSystem or ConceptMap (including a value set that includes codes from a contained code system),
  contained resources in a CodeSystem or ConceptMap, or a contained value set that itself contains resources. §Servers
  MAY reject resources that contain contained CodeSystems and ConceptMaps, but are not required to§

#### Supporting ConceptMaps

*(suites: `translate`, `translate2`)*

A server that supports `$translate` holds ConceptMaps in the same way it holds CodeSystems and
ValueSets, and the same rules apply:

* §The server SHALL accept ConceptMap resources in the `tx-resource` parameter, and use them for
  `$translate` requests in the same call§
* §The server SHOULD make pre-defined ConceptMaps available through the `/ConceptMap` endpoint for read
  and search, and SHALL support the `url` and `version` search parameters if it does§
* §The server SHALL support ConceptMaps that declare `sourceScope` / `targetScope` and ConceptMaps that
  do not§. A ConceptMap with no scope is still usable; it is only the server's ability to *find* it
  without being told which map to use that is affected

#### Human Representation 

* §All pre-defined code systems, value sets and concept maps SHALL have a web representation§ (as above) 

§The content on that page MAY be static or active; it is at the discretion of the server to decide what's on the page, but it SHOULD be more than just the json/xml for the resource§ (and it isn't limited to information in the resource, e.g. §the server MAY choose to make additional process/provenance/context information available§)

§The server MAY choose to make this content available at the end-point for the relevant resource§. e.g. a request for `{root}/CodeSystem/123` with an ```Accept``` header of 'application/fhir+json' returns the resource, and the same URL with an ```Accept``` header of 'text/html' returns a web page suitable for human consumption. §Servers are not required to do this; they MAY choose to make the content available elsewhere§.

§If the server chooses to make them available elsewhere, Servers SHALL populate the extension ```http://hl7.org/fhir/StructureDefinition/web-source``` in any resources it makes available with a `valueUrl` where the web view can be found. This SHALL be populated when the CodeSystem, ValueSet or ConceptMap is read, and also in any `$expand` of the value set (just for the root value set in this case)§.

### Common Parameters

These apply to `$expand` and `$validate-code` alike.

* §The server SHALL support the [tx-resource](https://jira.hl7.org/browse/FHIR-33944) parameter for passing related terminology§, per the rules above
* §If a server receives a terminology resource it does not process correctly, Servers SHALL return an error§

* §The server SHALL support supplements for the purposes of designations in different languages§
  * Clarification: §Servers SHALL not ignore supplements; if they don't support a relevant supplement (per the rules above), they SHALL return an error that they cannot process the supplement§ (e.g. if it is passed in a tx-resource parameter)
  * Whether servers actually accept and use supplements for the purposes of designations is a matter for negotiation with the server's relevant user base and whether there are other arrangements in place for supporting translation (e.g. SNOMED CT, LOINC)

* §The server SHALL support `system-version`, `check-system-version` and `force-system-version`, and
  SHALL observe the difference between them: `system-version` supplies a default that anything explicit
  in the value set overrides, `force-system-version` overrides the value set, and `check-system-version`
  produces an error if the value set asks for a different version§. See
  [Code System Versions](#code-system-versions)

### Caching

A terminology client - the validator, the IG publisher - validates and expands thousands of times
against the same value sets and code systems, and many of them are ones the server does not already
have, because the IG being built is what defines them. Re-sending those definitions on every call is
the single largest source of wasted traffic in the ecosystem. The `$cache-control` protocol lets a
client send each resource to the server once and refer to it by url thereafter.

The protocol is defined in the FHIR Tools IG - see
[Terminology Caching](http://hl7.org/fhir/tools/terminology-caching.html) for the protocol and the
reasoning behind it, and the
[$cache-control OperationDefinition](http://hl7.org/fhir/tools/OperationDefinition-cache-control.html)
for the formal definition. That IG is normative for the protocol; what follows is what the ecosystem
requires of a server that is part of it.

§Note that this replaces the earlier `cache-id` *parameter*. The cache-id is now issued by the server
and carried in an HTTP header, and the parameter is withdrawn: servers SHOULD NOT accept it§, and it is
no longer listed in `TerminologyCapabilities.expansion.parameter`.

#### Supporting the protocol

* §Servers SHOULD support `$cache-control`. This is not yet a SHALL§, but it makes a very large
  difference to build times and to network use, and it is expected to become one
* §A server that supports Servers SHALL declare the `cache-control` operation at the **system** level in
  `CapabilityStatement.rest.operation`§. A client uses the protocol only against a server that
  advertises it, and inlines the resources on every request against any other - correct, just not
  optimised
* §The operation declares `affectsState = true`; servers SHALL accept `start` and `end` by `POST`§

Note that declaring the operation has an immediate consequence: **the test runner uses it**. A server
whose CapabilityStatement advertises system-level `cache-control` will have each test suite's `setup`
resources front-loaded with `mode=start` and then referred to by url under the returned cache-id,
instead of being re-sent with every request. §The runner does not pass `sealed`, so it takes the
server's default, which SHOULD be `true` - a sealed cache holding exactly the suite's setup§. A server
that advertises the operation but does not implement it correctly will fail the whole suite rather than
one test, so declare it when it works, not before.

#### Identifying the cache

* §The cache-id SHALL be allocated by the **server**, and returned in the `cache-id` output parameter of
  a `mode=start` call§. A client does not invent one. This is what makes it possible for the server to
  say authoritatively whether a cache-id it is handed is one it actually has
* On subsequent requests the client sends the cache-id as the **`X-Cache-Id` HTTP header**, not as an
  operation parameter, so that it is transport metadata: readable by proxies and load balancers, and
  by the server before the body is parsed
* Caches are scoped to the endpoint and FHIR version they were started on. §A server SHALL NOT honour a
  cache-id on an endpoint other than the one that issued it§

#### Sealed and unsealed caches

* §A `mode=start` response SHALL report `sealed`, so that a client never has to assume a default§
* §A **sealed** cache - the default - holds exactly the resources front-loaded in the `start` call.
  Resources sent inline on later requests are used for that request and SHALL NOT be added to the cache§
* §An **unsealed** cache (`sealed = false`) SHALL accumulate each resource the server sees under that
  cache-id - whether sent as `tx-resource` or as the primary `valueSet` / `codeSystem` - the first time
  it is seen, and resolve it by reference thereafter§
* A client that asks for an unsealed cache takes on the consequences of shared mutable state on the
  server, in particular the need not to issue overlapping requests that populate and read the same
  cache concurrently. Sealing avoids that class of problem, which is why it is the default

#### Reporting a cache the server does not have

The three cases - never issued, released, timed out - are indistinguishable to the client unless the
server distinguishes them, so:

* §Where a `$validate-code`, `$expand` or any other operation carries an `X-Cache-Id` the server does
  not have, the server SHALL fail the request with HTTP **404** and an `OperationOutcome` whose issue
  carries `cache-id-unknown` from `http://hl7.org/fhir/tools/CodeSystem/tx-issue-type`§. It is the
  **coded issue**, not the status, that a client keys on: `cache-id-unknown` means the client's cache
  is gone and it should start a new one, where an unknown value set is an authoring error. A server
  that reports a lost cache as a content error sends implementers hunting for a mistake that is not
  there
* §`mode=end` for a cache the server does not have SHALL NOT be an error§. It returns HTTP 200, because
  the client's intent - that the cache be gone - is already satisfied
* §Servers SHOULD record why each cache-id they retired went away, and say which in the diagnostics§:
  never issued by this server, released by the client, or timed out through disuse. Only the last is
  fixed by checking more often, and the three otherwise look identical on the wire. A bounded record of
  the most recently retired cache-ids is enough; an id old enough to have fallen off the end honestly
  reports as never issued

#### Keeping a cache alive

A client can depend on a server-side cache it has not used for a long time, because its own local cache
is answering everything; the failure then shows up as the first rare code that does reach the server,
long into a build. `mode=check` exists for this.

* §`mode=check` SHALL return HTTP **200** whatever the answer§ - it is not an error to ask about a cache
  that is gone. A client polling its cache has to be able to tell "the server is up and says my cache
  is gone" from "I could not reach the server": the first means start a new cache, the second means
  retry, and collapsing them into a failed request loses exactly that
* §For a valid cache, the response SHALL carry `valid = true` and `sealed`, and SHOULD carry
  `resource-count` and `idle`§ (the idle time as it was *before* the check reset it)
* §The response SHOULD carry `timeout`, the server's idle timeout in seconds, where the server is
  willing to state one§. A client has no other way to discover it, and without it can only guess at how
  often to check
* §For a cache the server does not have, the response SHALL carry `valid = false` and an `outcome`
  parameter holding an `OperationOutcome` with the same `cache-id-unknown` issue that a request using
  the cache-id would have failed with§
* §**A successful check counts as use**, and SHALL reset the cache's idle timer§. A client that asks
  whether its cache is still there is by definition a client that still wants it, so no separate
  keep-alive mechanism is needed

#### Populating the cache

* §A client may send the same resource more than once under the same `url` + `version` - front-loaded at
  `start`, and again on later requests - and the server SHALL tolerate it§. A client is not expected to
  track what it has already registered
* §Every copy sent under a given `url` + `version` is required to be identical, so a server MAY treat
  any copy as authoritative - first, last, or any other§. §A server MAY verify that repeated copies
  match and reject a request that redefines a `url` + `version` with different content, but a client
  SHALL NOT rely on that check being made§
* The cache holds resource **definitions**, not expansions. A value set sent with an inline `expansion`
  has that expansion cached as supplied
* §Where the server supports [batches](#batch-validation) against an unsealed cache, every resource
  supplied anywhere in the batch - as `tx-resource` or as an entry's primary `valueSet` / `codeSystem` -
  SHALL be populated into the cache **before any entry is evaluated**. An entry may therefore refer by
  url to a resource supplied by a different entry, whatever order the two appear in, and population
  SHALL NOT depend on whether individual entries succeeded§. The batch's effect on the cache is
  all-or-nothing at the level of the batch, not the entry. None of this applies to a sealed cache,
  which does not grow

#### Caching and versionless references

Caching does not change which version a versionless reference resolves to, but it makes a disagreement
about it both more durable and harder to see.

* A resolution made once against the cache is reused for the life of the cache, so a single
  disagreement between client and server about what "latest" means is frozen in and repeated on every
  request that uses that cache-id, rather than being re-evaluated each time
* Because the client refers to a cached resource by url alone after the first send, such a mismatch is
  invisible on the wire
* §Content in the ecosystem SHOULD therefore pin versions explicitly on references between terminology
  resources wherever the exact version matters§. Caching makes an existing versionless-resolution
  disagreement worse, not better

### $expand

*(suites: `simple-cases`, `parameters`, `properties`, `exclude`, `search`, `notSelectable`, `inactive`,
`deprecated`, `fragment`, `big`, `overload`, `other`, `errors`, `default-valueset-version`, `version`,
`regex-bad`, `language`)*

#### Core behaviour

* §The server SHALL expand a value set given by `url`, by `valueSet` (a resource in the request), or by
  a resource passed in `tx-resource` and named by `url`§
* §The server SHALL echo all parameters - including ones it assumed a value for - in
  `ValueSet.expansion.parameter`§
* §The server SHALL report every code system version it actually used, as a `used-codesystem` expansion
  parameter with the value `{url}|{version}`. Where a supplement was used, Servers SHALL also report
  `used-supplement`§; where another value set was imported, `used-valueset`. This is how a client knows
  what the expansion actually depended on
* §The server SHALL populate `expansion.identifier` and `expansion.timestamp`§
* §The server SHOULD populate `expansion.total` where it knows the total§
* §The server SHOULD return hierarchical expansions when possible§ (this is not a technical requirement, but comes up as important to authors)
* §The server SHALL support `excludeNested`, which forces a flat expansion§
* An unknown code named in an enumerated `include` is skipped, not an error: the expansion contains
  the codes that do exist, and no issue is raised
* §Where the expansion is knowingly incomplete - the underlying grammar is unbounded, or the server returned a base subset - the expansion SHALL be marked as unclosed rather than presented as complete§.
  §That remains so when the value set also includes codes that could be counted: an unbounded include
  makes the whole expansion unclosed, with no `total`§ *(test: `expand-langcodes-other-include`)*
* §Where a value set gives its own display for an enumerated code (`ValueSet.compose.include.concept.display`),
  that SHALL be the display in the expansion, and the code system's display SHALL be returned as a
  designation with the use SNOMED CT `900000000000003001` (Fully specified name), as in the
  specification's example. Where the value set's display is the code system's display, that designation
  MAY be left out§ *(suite: `designation-display`, test: `designation-display-expand-custom`)*

#### Expansion parameters

* §The server SHALL support `count` and `offset`§. `offset` is used by the ecosystem's clients only with
  the value 0, but both are tested
* §The server SHALL support `activeOnly`, `includeDesignations`, `includeDefinition`, `property` and
  `designation`§
* §A `designation` value is a token: `system|code`, or a bare code, which SHALL match a designation whose
  language is that code or whose use has that code (in any system)§. `designation=nl-NL` is the same as
  `designation=urn:ietf:bcp:47|nl-NL`. A language matches exactly: `de-CH` does not select `de` designations
* §The server SHALL support `displayLanguage`, and the `Accept-Language` header, and
  `ValueSet.language`§, as specified in [Languages](languages.html)
* §The server SHALL support `filter` (text search)§. The ecosystem makes no requirements about the
  *quality* of the text search - only that the parameter is supported and that obvious matches are
  found and obvious non-matches are not *(suite: `search`)* (the search tests require only that exact matches are found)
* §The server SHALL support `abstract` in the sense described under [notSelectable](#inactive-deprecated-and-not-selectable-codes)§
* §The server SHOULD support `default-valueset-version`, which supplies a version for imported value sets that are referenced without one§. §Where a `default-valueset-version` is supplied and names a value set version that does not exist, the server SHALL return an error rather than silently falling back§
  *(suite: `default-valueset-version`)*

#### Filters

§The server SHALL support all the filters defined in the base specification, for all the code systems it
supports, and SHALL observe the distinctions between them *(suites: `simple-cases`, `tho`)*§:

* `is-a` includes the code named in the filter as well as everything below it
* `descendent-of` excludes the code named in the filter - that is the only difference from `is-a`
* `is-not-a` excludes the code named in the filter *and* everything below it; everything else in the
  code system, including the code above it and other branches, is included
* `child-of` includes the direct children only, and not the code named in the filter
* `=`, `in`, `not-in`, `exists` and `regex` on concept properties
* §A `regex` filter SHALL match the whole value§ - the code, the property value or the display it is
  applied to - not just part of it, for every code system: the pattern is treated as
  `^(?:pattern)$`. So `code2|code3` selects the codes `code2` and `code3`, and not `code2a` (anchoring
  the pattern as `^code2|code3$` gets this wrong); `.*glucose.*` finds values that contain "glucose",
  `glucose` only a value that is exactly that *(tests: `simple-expand-regex`,
  `simple-expand-regex-alt`, `snomed-expand-display-regex`)*
* §Hierarchy SHALL be followed however the code system states it - by nesting, or by a `parent` /
  `subsumedBy` property. A code system may state more than one parent for a concept, which nesting
  cannot express, and the filters SHALL honour all of them§
* §A filter the server does not understand, or a filter with no value where one is required, SHALL
  produce an error§ - not an empty or a partial expansion
* §A filter that selects by concept (`is-a`, `is-not-a`, `descendent-of`, `child-of`, `descendent-leaf`,
  `generalizes`, `=`, or `in` with any code of its list) on a code that is not in the code system SHALL
  NOT be evaluated as if it were a real code§. In particular, `is-not-a` on an unknown code does not
  select every code in the code system. In `$expand`, §the server SHALL either refuse to expand the value
  set (4xx), or leave out the include the filter is in and say so in an `expansion-issue` warning§; in
  `$validate-code`, §the value set is invalid: the code is not in it, and an error says that the value set
  is not valid, and why§ *(tests: `simple-expand-isa-invalid`, `simple-validate-isa-invalid`,
  `simple-expand-isnota-invalid`, `simple-validate-isnota-invalid`)*

#### Properties in expansions

*(suite: `properties`)*

* §Where the expansion request asks for properties - with the `property` parameter, or with `ValueSet.compose.property` in the value set definition - the server SHALL return them, unless it does not know them§
* §`ValueSet.compose.property` SHALL be supported in both its forms: an enumerated list of property codes, and `*` meaning every property the code system defines§
* §The server SHALL declare the properties it returned in `ValueSet.expansion.property`§, giving each
  one's `code` and, where it has one, its canonical `uri`
* §The server SHALL return the values in `ValueSet.expansion.contains.property`§
* §`ValueSet.expansion.property` declares the properties of the codes the expansion returns. An
  expansion that returns no codes - `count=0`, asking only for the total - needs no declarations, but MAY
  have them§ (a server may declare the properties of the whole value set, e.g. `status` because it has
  inactive codes); the test cases accept either
* §**In R4**, `ValueSet.compose.property`, `ValueSet.expansion.property` and `ValueSet.expansion.contains.property` do not exist as elements. An R4 server SHALL read and write them as the cross-version extensions  `http://hl7.org/fhir/5.0/StructureDefinition/extension-ValueSet.compose.property`, `http://hl7.org/fhir/5.0/StructureDefinition/extension-ValueSet.expansion.property` and `http://hl7.org/fhir/5.0/StructureDefinition/extension-ValueSet.expansion.contains.property`§. This
  is a requirement, not an option: an R4 server that ignores the request or drops the response is
  not conformant. [R4 and the Test Cases](r4.html#properties-in-expansions) has worked examples of
  both

#### Imports, exclusions and multiple versions

* §The server SHALL support `compose.exclude` in all its forms: excluding enumerated codes, excluding by
  filter, and excluding by importing another value set *(suite: `exclude`)*§
* Excluding everything that was included is not an error - it produces an empty expansion
* §The server SHALL support a value set that includes two versions of the same code system, and SHALL
  keep the versions distinct§: a code enumerated from one version is not thereby selected from the
  other, and an exclusion scoped to one version does not remove the code from the other
  *(suite: `overload`)*
* §Where an include names no version, the server resolves it to its default for that code system; where a `system-version` parameter is also supplied, it is only a default, and SHALL NOT override a version the value set states explicitly§

### $validate-code (ValueSet)

*(suites: `validation`, `version`, `language2`, `permutations`, `overload`, `notSelectable`, `inactive`,
`deprecated`, `errors`, `fragment`, `other`, `tho`)*

* §The server SHALL support validating `code` + `system` (+ `version`) (+ `display`), `Coding`, and
  `CodeableConcept`§. §A CodeableConcept SHALL be validated as a whole: the result is true if any of its
  codings validates, and the issues report what was wrong with the others§
* §The server SHALL support `valueset-membership-only`§, which restricts the check to whether the code is in
  the value set (not its display, status, and so on)
* §The server SHALL support language correctly§ (same locations/rules as `$expand`)
* §The server SHALL support the [inferSystem](https://jira.hl7.org/browse/FHIR-41431) parameter§. §Where `inferSystem` is true and the value set contains the same code in two code systems, the server SHALL report the ambiguity as an error rather than choosing one§
* §The server SHALL support `lenient-display-validation`, and SHALL distinguish the two answers: with it set, a display that is wrong but recognisable produces a warning; without it, an error§
* §The server SHALL support `abstract`§, which says whether the caller will accept a code that is not
  selectable

Return parameters:

* §the server SHALL return a result parameter, along with a message summarising the reason why if result = false§
* §any errors and warnings SHALL be itemised in an  `issues` parameter with paths to the actual locations so a validator can locate the issue correctly§
* §any issue entries in the OperationOutcome SHALL have a severity, type, expression, details.coding, and details.text. The coding SHALL be taken from the `http://hl7.org/fhir/tools/CodeSystem/tx-issue-type` system, and helps validators process the errors correctly§. The diagnostics property may be populated; this is ignored by the test cases 
* the correct value for issue.type and issue.details.coding may be found in the text cases. At least with regard to issue.type, the correct code is sometimes unclear, and more than one type is accepted
* §the server SHALL return the code system and code against which validation was based§ (`system` and `code` parameters)
* §The server SHOULD return the version against which validation was based§ (there are corner case exceptions, e.g. where there is no version on the code system)
* §The server SHOULD return a display for the code (`display` parameter)§ but this is not always possible (e.g. some codes do not have displays) or required for some causes of validation failure
* §The server SHALL return a `x-caused-by-unknown-system` parameter for each code system it did not support§. This helps validators inform users of missing resources
* §The server SHOULD return a `normalized-code` parameter where appropriate§ (e.g. case insensitive code systems, code systems with complex grammars)
* §The server SHOULD return an issue with tx issue type ```processing-note``` when it has not fully validated the code§ (e.g. when an SCT expression is not validated against the MRCM)

§The difference between "this code is not valid" and "this code is not in this value set" is a real one,
and the `tx-issue-type` coding SHALL say which: `invalid-code` for the first, `not-in-vs` for the
second. A message SHALL name both the code and the value set or code system it was checked against§.

### $validate-code (CodeSystem)

The same rules apply, less the value set. `CodeSystem/$validate-code` is tested separately throughout
(the test cases call it `cs-validate-code`), because a server can get one right and the other wrong.

* Where the server holds the code system but the code is not in it, the answer is `result = false` with
  an `invalid-code` issue, not an error
* Where the server does not hold the code system at all, that is an error
* §A CodeableConcept is validated against the code system the request names, or with no `url`, against
  the one code system among its codings that the server knows, whatever order the codings are in. A
  coding from a code system the server does not know is then reported with a warning that the code
  system could not be found, and the result is true where the known coding is valid§ - not with the
  value set message that another coding is in the value set: there is no value set *(tests:
  `validation-unknown-systems-cs-cc-unknown-known`, `-known-unknown`, `-unknown-known-bad`)*

### Batch validation

*(suite: `batch`)*

* §The server SHOULD support batch validation: a `$validate-code` request carrying repeated `validation`
  parameters, each one a `Parameters` resource describing one code to validate§. This is what makes
  validating a large resource affordable
* Batches are made with `$batch-validate-code`, on both `ValueSet` and `CodeSystem`, and each entry means
  what it would mean to that type's `$validate-code`: on `CodeSystem`, `url` names the code system, and an
  entry with no `url` is validated against the code system its `coding` / `codeableConcept` names
* Parameters given at the top level of the request - `url`, `tx-resource`, `lenient-display-validation`
  and so on - apply to every validation in the batch
* A parameter given inside an individual `validation` overrides the top-level one for that validation
  only
* §A batch response SHALL contain one `validation` parameter for each one in the request, **in the same
  order**, each holding either the `Parameters` that `$validate-code` would have returned, or an
  `OperationOutcome` where that one validation could not be performed§
* §One bad validation in a batch SHALL NOT fail the batch§: the others are still answered

### $lookup

*(suites: `simple-cases`, `parameters`, `omop`, `UCUM`, `icd-11`, `snomed`)*


* §The server SHALL return `display`, and the `name` of the code system, and its `version`§
* §The server SHALL support the `property` parameter, including `property=*`, which asks for every
  property the code system defines for the concept§
* §Where `property=*` is asked for, the server SHALL return `definition`, the hierarchy (`parent` and
  `child` properties), and the standard concept properties it knows - `inactive`, `notSelectable`,
  `status` - as well as the code system's own properties, at its discretion§
* §The server SHALL return designations, with their `use` and, where known, their `language`§
* §The server SHOULD return `abstract`§
* §`code` SHALL be echoed as it was asked for, not normalised. Where the server normalises the code, the
  normal form belongs in the `code` *property*§, which is what that property is for
* §Where the code is not valid, the server SHALL return a 4xx and an `OperationOutcome`§

### $subsumes

*(suites: `simple-cases`, `tho`, `snomed`, `UCUM`, `mimetypes`, `langcodes`, `tx.fhir.org`)*

* §The server SHALL support `$subsumes` on `CodeSystem`, in both forms: `system` + `codeA` + `codeB`,
  and `codingA` + `codingB`§
* §The server SHALL return an `outcome` parameter with one of `equivalent`, `subsumes`,
  `subsumed-by`, `not-subsumed`, or `unknown`§
* §`equivalent` SHALL be returned when the two codes are the same code, and when they are two spellings
  of the same thing in a code system whose grammar makes that possible§
* §Subsumption SHALL be transitive: a code subsumes its distant descendants, not just its direct
  children§
* §Subsumption SHALL follow the hierarchy however the code system states it. Where the code system states hierarchy with a `subsumedBy` or `parent` property rather than by nesting, the server SHALL read it, including where a concept has more than one parent§
* Two codes with a common ancestor, but neither on the other's path to it, are `not-subsumed`. So are
  two parents of the same code
* §Where either code is not valid, or not in the code system, or the version or system named is one the
  server does not have, the server SHALL return a 4xx with an `OperationOutcome`. The message SHALL
  name the code and the code system§
* §Where the code system's structure does not settle the question, the server SHALL say so rather than
  guessing§. Finding no known relationship is not the same as establishing that there is none: see
  [SNOMED CT](#snomed-ct) and [Mime Types](#mime-types-bcp-13), where this distinction is tested in
  detail

### $translate

*(suites: `translate`, `translate2`, `omop`, `tx.fhir.org`)*

§A server that holds ConceptMaps SHALL support `ConceptMap/$translate`§. This section is new, and the
tests are correspondingly more detailed than the text; where they disagree, the tests are right.

The `translate-check` suite (`tx.fhir.org` mode) tests something that is not a requirement: tx.fhir.org
using the ConceptMaps it holds to comment, in `$validate-code`, on the codings of a CodeableConcept -
a hint where a map relates a code only to other codes than the ones it is with, a warning where a map
says it has no mapping, or is not related to one of them.

#### Naming the concept to translate

* §The server SHALL accept the source concept as `sourceCode` + `sourceSystem`, as `sourceCoding`, or as
  `sourceCodeableConcept`§
* §**In R4** the same parameters are named `code` + `system`, `coding` and `codeableConcept`, and the
  target system is `targetsystem` (lower case s) rather than `targetSystem`. An R4 server SHALL accept
  the R4 names§
* §The server SHALL accept `targetSystem`, and SHOULD accept `targetScope` (`target` in R4), to
  constrain what the answer may be§
* §Where the concept is a CodeableConcept (`sourceCodeableConcept`, `targetCodeableConcept`, or
  `codeableConcept` in R4), the server SHALL consider every coding in it, not just the first§. The
  specification says the server "can translate any of the coding values ... as it chooses": that lets
  the server choose which of the codings to translate, not leave some of them unexamined. So a
  CodeableConcept whose first coding cannot be translated and whose second can SHALL be translated, and
  `result` is true if any coding was translated. §tx.fhir.org SHALL translate every coding that can be
  translated, returning the matches for each, and where none can, SHALL say why for each coding§
  *(tests: `translate-cc-second-coding`, `translate-cc-both-codings`, `translate-cc-no-coding`)*

#### Choosing the ConceptMap

* §Where the request names a map with `url`, the server SHALL use that map and no other§. Naming a map
  does not exempt it from the scope rule below: a client cannot put an out-of-scope code into a map's
  scope by nominating the map, so the answer is still that the map does not apply
* §Where the request names no map, the server SHALL find the ConceptMaps whose `sourceScope` and
  `targetScope` fit the request, and use them. A server MAY decline to do this - not every server is
  willing to choose a map on the client's behalf - in which case Servers SHALL say so rather than returning
  an empty result§
* §A map applies to a source code only where that code is within the map's `sourceScope`.
  `sourceScope` *limits the scope of the map*, so a code outside it is not the map's business at all:
  the map is not a candidate - whether the server chose it or the client named it - and in particular
  its `unmapped` SHALL NOT fire for that code§. Were it otherwise, a map with `unmapped mode = fixed`
  would answer for every code in the code system its group names, whatever its author declared, and
  `sourceScope` would have no effect on any map that has an `unmapped` - which is most of them
* §Where the request names a map and that map gives no translation, the server SHALL say why, in an
  `issues` parameter (an OperationOutcome, as in `$validate-code`) with an `error` for each reason§. The
  answer is still a successful operation (HTTP 200) with `result = false`. The reasons are:

  | Reason | `tx-issue-type` | test |
  | --- | --- | --- |
  | the map is not known to the server | `not-found` | `translate-map-unknown` |
  | the code is not in the map's `sourceScope` | `not-in-vs` | `translate-6b` |
  | the map has no group from the code's system to the requested target | `code-rule` | `translate-map-no-group` |
  | the map's targets for the code are not in the requested `targetScope` | `not-in-vs` | `translate-map-target-scope` |
  | the groups that apply have no mapping for the code | `code-rule` | `translate-map-no-mapping`, `translate-4` |

  A map the server does not know is therefore *not* a 4xx: the client asked a question about a code,
  and the answer is that it cannot be translated, and why. Each issue names the map as `{url}|{version}`
  and the code
* §Where the request names no map and nothing is translated, a server MAY report the same issues, one
  for each candidate map - a map whose source system is the code's system, and whose target system is
  the requested `targetSystem`, or whose `targetScope` is the requested `targetScope`, or one of whose
  group target systems is a system the requested `targetScope` draws on - naming each map as
  `{url}|{version}`. tx.fhir.org SHALL do so§ *(tests: `translate-6a`, `translate-scope-2`)*. This was
  agreed with the Ontoserver team as optional for servers in general: which maps a server considers when
  it chooses for the client is its own business
* §Every match SHALL report in `originMap`, as `{url}|{version}`§, the map the server **entered** - not
  the map that ultimately supplied the value. Where a delegation was followed, the match belongs to
  the delegating map. **In R4** this parameter is named `source`

#### The result

* §`result` SHALL be true where any valid mapping was found, and false where none was§. As the
  specification says, `result` can only be true if at least one match has a relationship other than
  `not-related-to`. §There are several different ways of not translating a code, and a server SHALL
  distinguish them§:

  | | `result` | `match` |
  | --- | --- | --- |
  | a map applies and says explicitly that there is no mapping | `false` | one, with `noMap = true` and no `concept` |
  | a map applies, has no element for the code, and its `unmapped` fires | `true` | the unmapped concept |
  | a map applies, but has no element for the code and no `unmapped` | `false` | none |
  | no map applies at all | `false` | none |

  None of these is an error: each is a successful operation with a negative answer, so it returns HTTP
  200 with a `message` saying why (and, where a map was named, the `issues` above) - not a 4xx
* §Each mapping SHALL be returned as a `match` parameter, whose parts are `concept` (the target Coding),
  `relationship`, `originMap`, and `sourceConcept` (the Coding that was translated)§. §**In R4** the
  relationship is reported in `equivalence`, using the R4 codes (`equivalent`, `narrower`, `wider`,
  `relatedto` ...), and the R5 `relationship` element SHALL NOT be present§; in R5 it is the other way
  round
* §`sourceComment` SHALL be returned where the ConceptMap element carries a comment§
* §Where the target concept of a match is not in the normal form of its code system (an ICD-11 map
  written with short codes, say, where the normal form uses entity ids), the server SHALL also return
  `normalized-concept` in the match: the same concept as a Coding in the code system's normal form -
  the same normal form `$validate-code` reports in `normalized-code`. `concept` is still the target
  as the map states it§. This applies to any code system
* §The server SHALL check each target concept it returns against its code system. Where the server
  does not know the target code system, the match SHALL carry a `note` part saying that the code
  system is not known and the code has not been validated§. §Where the target code is not valid in its
  code system, the match is still returned as the map states it, and the response SHALL carry an
  `error` parameter saying that the target code is not valid - one for each such target§. (A code
  system whose content is a fragment cannot say a code is not in it, so neither applies there)
* §Where the code to translate is not in the normal form of its code system, the server SHALL look
  for map elements with the code as given and then with its normal form, so an element written in
  the normal form applies to the code in any form§. The map's own codes are not normalised: an
  element written in some other form matches only that code, and a code given in the normal form
  does not match it. This applies to any code system
* §The server SHALL support all the relationship types, and map them correctly between R4 and R5§

#### No-map and unmapped

* §Where the ConceptMap explicitly states that a code has no mapping - `noMap` in R5, a target with no
  code in R4 - the server SHALL return a `match` with `noMap = true` and **no** `concept`, and
  `result = false`§. "There is definitively no mapping" is still an answer, not a failure: the match
  is how the client tells it apart from a map that simply has nothing to say about the code
* `unmapped` answers the question "this map covers the code, but has no element for it". A code that
  is outside the map's `sourceScope` is not covered at all, and is disposed of by the scope rule above
  rather than by `unmapped`
* §The server SHALL support `ConceptMap.group.unmapped` in its modes§:
  * `fixed`: any code not otherwise mapped translates to the stated code - or, where the `unmapped`
    names a value set rather than a code, to every code in it (see below)
  * `other-map`: the translation is delegated to the named ConceptMap, and `used-conceptmap` reports it

#### Value sets in place of codes

*(suite: `translate`; R5 and later - an R4 ConceptMap has no value sets)*

A ConceptMap can name a value set where it would otherwise name a code, on either side of a mapping.
These are not all equally easy to support, and the requirements differ accordingly.

Where the value set is on the side being translated *to*, supporting it means expanding the value set
and returning its codes - one expansion per value set, however many codes are translated:

* §Where a target names a value set rather than a code (`ConceptMap.group.element.target.valueSet`),
  the server SHALL treat every code in the value set as a target of the element: one `match` for each,
  with the target's relationship§
* §Where a group's `unmapped` has mode `fixed` and names a value set rather than a code
  (`ConceptMap.group.unmapped.valueSet`), the server SHALL translate any code not otherwise mapped to
  every code in the value set§
* §**In reverse**, where an element names a value set rather than a code
  (`ConceptMap.group.element.valueSet`), the server SHALL treat every code in it as a source concept of
  the element§

Where the value set is on the side being translated *from*, supporting it means deciding whether an
element applies by checking the code being translated against the value set - for every such element
in every candidate map, on every translation. That can be expensive, so it is optional:

* §A server MAY match the code being translated against an element that names a value set
  (`ConceptMap.group.element.valueSet`) - and, in reverse, against a target that names a value set - and
  is not required to§. A server that does not match codes against these value sets does not use such
  elements to translate; the code is then translated as if they were not there (by the group's
  `unmapped`, if it has one). The tests that depend on this matching are `tx.fhir.org` mode

#### Reverse translation

* §**In R5**, the reverse direction is expressed by naming the *target* concept: `targetCode`,
  `targetCoding` or `targetCodeableConcept`. The `reverse` parameter does not exist in R5, and a server
  that receives Servers SHALL return a 4xx with a `not-supported` issue rather than guessing what was meant§
* §**In R4**, the `reverse` parameter does exist, and an R4 server SHALL support it, as well as the
  `targetcode` form§

### $closure

`$closure` is tested by the `closure` suite, and its requirements are not yet written up here.

### $compare

The `$compare` operation - determining whether two value sets are equivalent, or one a subset of the
other, or they overlap, or they are disjoint - is being trialled on tx.fhir.org. It is **not** a
requirement for registration in the ecosystem, and its tests are gated behind the `tx.fhir.org` mode.
This section will be written when the operation is settled.

### Code System Versions

*(suites: `version`, `overload`, `default-valueset-version`, `valueset-version`)*

Version handling is the largest single body of tests in the suite, because it is where servers most
often differ. The rules:

* §Where the request or the value set names a version, that version SHALL be used§
* §Where neither does, the server uses its own default, and SHALL report which version it used§ - in
  `used-codesystem` for `$expand`, and the `version` parameter for `$validate-code`
* `system-version` supplies a **default**. Anything the value set states explicitly overrides it
* `force-system-version` **overrides** the value set
* §`check-system-version` SHALL produce an error where the value set asks for or resolves to a different version§
* §Validating a code against a version it does not exist in SHALL fail§, even where the code exists in
  another version of the same code system
* §Validating a display against the wrong version SHALL fail in the same way: displays are
  version-specific§
* A CodeableConcept may carry codings from more than one version of a code system, and that is not in
  itself an error

### Inactive, Deprecated and Not-Selectable Codes

Code systems vary in whether codes and/or designations can be labelled as inactive, and if they do, how it is done. 
SNOMED CT defines 'inactive' explicitly. For other Code Systems, codes or designations are labelled as 'should not use' 
in any fashion, they are regard as inactive.

For the CodeSystem resource:
- a concept that has a 'http://hl7.org/fhir/concept-properties#status' property value of 'inactive' or 'retired' is inactive
- a status of 'deprecated' does not make a concept inactive - the concept is still valid to use, though its use is discouraged
- if there is no status property for a concept, the standards-status extension (see below) may provide the status
- for a designation, the only way to denote inactive (at this time) is to use the standards-status extension.

For LOINC, a code whose `STATUS` is `DISCOURAGED` is inactive. Whether a code whose `STATUS` is `DEPRECATED` is inactive has not been settled yet (it is under discussion). Until it is, §a server MAY treat a DEPRECATED LOINC code as either active or inactive§, and the test cases accept both: `inactive` is optional on DEPRECATED LOINC codes in expansions.

If a concept is defined as inactive:
* §inactive SHALL be true when an inactive concept is found in an expansion§ 
* §in expansions, the status property SHALL be populated with a status indicating why the concept is inactive (usually 'inactive', 'retired', or 'withdrawn'). This is not optional - a server that knows a concept is inactive SHALL say why§
* §the return value from $validate-code for the concept SHALL include a warning that the code is invalid, and the parameters 'inactive' and 'status' SHALL be populated§

If a designation is defined as inactive:
* §if an inactive designation is included in an expansion, Servers SHALL either have a standards-status extension with a value of either 'withdrawn' or 'deprecated', or a use code of 'http://snomed.org/info#900000000000546006'§
* if provided as the display to $validate-code, an inactive display causes a warning that the display is no longer current (but it is valid)

§A concept may also be deprecated or withdrawn *by the value set* rather than by the code system, using
the `valueset-deprecated` or `standards-status` extension on `ValueSet.compose.include.concept`. A
server SHALL honour that too§, and report it in the same way *(suite: `deprecated`)*.

Not-selectable is a different thing again: the code exists and is valid, but it is not meant to be used
in an instance *(suite: `notSelectable`)*.

* A concept is not selectable where it carries a property whose canonical uri is
  `http://hl7.org/fhir/concept-properties#notSelectable` with the value true - see
  [Concept Properties](#concept-properties) for how that property is recognised
* §`notSelectable` SHALL be usable as a filter, with both the `=` and the `in` operators§
* §In an expansion, a not-selectable concept SHALL be marked `abstract`§
* §`$validate-code` SHALL accept a not-selectable code only where the request says it will take one:
  with `abstract = true` the code validates, and without it the server SHALL report that the code is
  not selectable§
* §Where the code system says nothing about whether a concept is selectable, the server SHALL NOT assume
  either answer§

### Extensions

§The listed extensions SHALL be supported§:

* `http://hl7.org/fhir/StructureDefinition/codesystem-alternate` - if code system has alternate codes (TODO: this is subject to further discussion)
* `http://hl7.org/fhir/StructureDefinition/codesystem-conceptOrder` - §if code system has order, then this SHOULD be echoed§ (nothing else needed)
* `http://hl7.org/fhir/StructureDefinition/codesystem-label` - §if code system supports 'labels', then this SHOULD be echoed§ (nothing else needed)
* `http://hl7.org/fhir/StructureDefinition/coding-sctdescid` - if sct is in scope (exact use cases need discussion)
* `http://hl7.org/fhir/StructureDefinition/itemWeight` - echo in value set if defined in code system or value set
* `http://hl7.org/fhir/StructureDefinition/rendering-style` -  echo in value set if defined in code system or value set
* `http://hl7.org/fhir/StructureDefinition/rendering-xhtml` -  echo in value set if defined in code system or value set
* `http://hl7.org/fhir/StructureDefinition/valueset-concept-definition` - populate if requested in expansion request
* `http://hl7.org/fhir/StructureDefinition/valueset-deprecated` - populate in the response if code system concept is deprecated
* `http://hl7.org/fhir/StructureDefinition/valueset-supplement` - check for this, blow up if supplement is properly supported
* `http://hl7.org/fhir/StructureDefinition/valueset-label` - echo in value set if defined in code system or value set
* `http://hl7.org/fhir/StructureDefinition/valueset-conceptOrder` - echo in value set if defined in code system or value set
* `http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status` - may be found on either a concept or a concept designation. The status codes 'withdrawn' and 'deprecated' mean that the concept / designation is inactive. In addition, it might be found on a ValueSet.compose.include.concept to indicate that the concept's inclusion in the value set is deprecated/withdrawn etc

Note that some of these extensions may be supported by rejecting instances that contain them, depending on the 
specific use cases that the server supports. E.g., if the server does not support externally derived code systems 
then the code system extensions are not relevant.

#### Implicit rules

*(suite: `implicit-rules`)*

§A resource with `implicitRules` the server does not understand SHALL NOT be used: the server SHALL
refuse the request as an error in the request (4xx), with an issue that says where the implicit rules
are§. The rules may change the meaning of anything in the resource, so they are treated like an unknown
modifier extension on it. This applies to a value set, a code system (including one a value set
includes, and a supplement), a concept map, and the request's own `Parameters` resource, for every
operation. §Servers SHALL accept `https://hl7.org/fhir/implicit-rules/omitted-mandatory-interversion-code`§
(content converted between FHIR versions that left out a code the other version requires); the tests
don't cover it.

In R4, several R5 elements are carried as cross-version extensions. Those are not optional either - see
[R4 and the Test Cases](r4.html), and `ValueSet.compose.property` above.

### Code System Specific Requirements

The requirements above apply to every server. The requirements below apply only to a server that
supports the code system in question, and each corresponds to a [mode](testcases.html#modes) in the
test runner. §A server declares which of these apply to it by the modes it asks to be tested in; a
server that claims a mode SHALL pass that mode's tests§.

#### SNOMED CT

*(mode: `snomed`; suites: `snomed`, `sct-ecl`)*

§The SNOMED tests run against a fixed test subontology, not against a real edition: it is published in
the `tx-source` directory of this IG's repository, under the edition
`http://snomed.info/xsct/31000003106`. A server that claims the `snomed` mode SHALL load it, because
the tests assert specific concepts, displays and counts that only that subontology has§.

* §The server SHALL support the [implicit value sets](ecosystem.html#snomed-ct-implicit-valuesets): `?fhir_vs` (all of SNOMED), `?fhir_vs=isa/{sctid}`, `?fhir_vs=refset/{sctid}` and `?fhir_vs=ecl/{expression}`§. §Where the implicit value set names a refset or a concept that does not exist, the server SHALL return an error naming the value set that was asked for§
  * The ECL in `?fhir_vs=ecl/` is URL-encoded in the value set URL, as the SNOMED CT on FHIR page
    writes it *(test: `snomed-expand-implicit-ecl`)*
  * §The implicit value set URL may name an edition, and a version, as well as the generic
    `http://snomed.info/sct?fhir_vs...` form, and the server SHALL draw the value set from the
    edition and version so named§:
    * `http://snomed.info/sct/{edition}?fhir_vs...` - the latest version of that edition the server
      has *(test: `snomed-expand-implicit-edition`)*
    * `http://snomed.info/sct/{edition}/version/{date}?fhir_vs...` - that version *(test:
      `snomed-expand-implicit-version`)*
    * `http://snomed.info/sct?fhir_vs...` - the edition and version the request asks for with
      `force-system-version`, `system-version` or `check-system-version`, where it asks; otherwise the
      server's default edition *(tests: `snomed-expand-implicit-system-version`,
      `snomed-validate-implied-refset-map`)*. This includes the check that the concept or reference
      set the URL names exists: a concept that is only in the edition the request asks for is found.
      An edition or version named in the URL itself is not overridden by these parameters
* §The server SHALL support the `concept` filter with `in`, `is-a`, `descendent-of`, `descendent-leaf`,
  `is-not-a` and `child-of`, and the SNOMED-specific `expressions` filter§:
  * `descendent-leaf` is the descendants of the concept that have no children of their own; the
    concept itself is never included *(test: `snomed-expand-descendent-leaf`)*
  * `in` takes a comma-separated list of concepts, and means any of them *(tests:
    `snomed-expand-concept-in`, `snomed-validate-concept-in`)*. A listed concept that is a reference
    set stands for its members *(not yet tested)*
  * §A reference set whose members are not concepts - a language reference set's members are
    descriptions - can't be used with `in`: `$expand` and `$validate-code` SHALL fail with a 4xx§, not
    treat the members as concepts *(tests: `snomed-expand-concept-in-language-refset`,
    `snomed-validate-concept-in-language-refset`)*
  * §The server SHALL accept `code` as the same filter property as `concept`§: value sets in
    production use the two interchangeably *(tests: `snomed-expand-code-in`, `snomed-validate-code-in`)*
* §The server SHALL support the `display` filter with the `regex` operator§ - published value sets
  (VSAC among them) select SNOMED CT concepts this way. Since a concept has many descriptions, possibly
  in many languages, the filter is defined as follows *(tests: `snomed-expand-display-regex`,
  `snomed-validate-display-regex`, `snomed-expand-display-regex-nl`)*:
  * §A concept SHALL be considered a match when at least one of its active descriptions in the chosen language matches
    the pattern§. Every active fully specified name and synonym counts, preferred or acceptable, not
    just the preferred term; text definitions do not count (they are not displays), and neither do
    inactive descriptions
  * The pattern matches the whole term, as for every `regex` filter (see [Filters](#filters)) -
    `.*hematoma.*` finds terms that contain "hematoma", `hematoma` only a term that is exactly that -
    §and the match SHALL be case-sensitive§
  * §Only one language SHALL be searched, chosen as follows: the first language the request names - the
    `displayLanguage` parameter, or if there is none, the HTTP `Accept-Language` header - that the
    edition has descriptions in; if the request names none of the edition's languages, or no language
    at all, the edition's default language§ (English for the International Edition and for the test
    edition). §Descriptions in other languages SHALL NOT be searched§, even where they would match.
    So the same value set, expanded with `displayLanguage=nl` against an edition that has Dutch
    descriptions, matches Dutch terms and not English ones
  * The restriction to one language is deliberate: matching a regex means testing every description
    of the edition, and on a multi-language edition testing all of them costs several times as much,
    for a result that mixes languages the requester did not ask for
* §The server SHALL support post-coordinated expressions, and SHALL observe whether the value set allows
  them§:
  * §where the value set says `expressions = false`, a well-formed expression SHALL be rejected as not
    in the value set§, even where its focus concept is in the value set
  * §where the value set says `expressions = true`, a well-formed expression whose focus concept is in
    the value set SHALL be accepted§
  * where the value set enumerates codes, an expression is in the value set only where the expression
    *itself* is enumerated. Enumerating its focus concept does not admit it
* §Expressions SHALL be parsed according to the SNOMED CT compositional grammar (SCG). In particular the
  comma before an attribute group is optional, so an attribute set followed directly by a group SHALL
  be accepted, and normalises to the form with the comma§
* §`$validate-code` on an expression SHALL check the expression against the machine-readable concept
  model (MRCM) where the server has it§, and report a violation as an error: an attribute outside its
  domain, a value outside its range, an attribute used more times than its cardinality allows, an
  ungrouped attribute written inside a relationship group, laterality on a body structure
  that is not in the lateralizable reference set, and the concrete-value rules (a concrete value where
  a concept is required, or the reverse, and concrete values outside their stated range)
* §An attribute the MRCM marks as grouped but written outside a relationship group (the Close To User
  Form of the SNOMED postcoordination guide) is not an error: the server SHALL apply the
  "Adding a Self-grouped Attribute" transformation, so that `40468003:363698007=10200004` is
  equivalent to `40468003:{363698007=10200004}` for validation, rendering and subsumption§
* An attribute with more than one domain is valid in any of them
* §Where the server cannot fully check an expression, Servers SHALL say so with a `processing-note` issue
  rather than silently passing it§
* §`$subsumes` SHALL work between expressions, and between an expression and a precoordinated concept,
  in both directions. Where the structure of the two expressions does not settle the question - they
  refine different attributes, or the same attribute with unrelated values - the server SHALL return an
  error saying it cannot determine the relationship. Finding no relationship is not the same as
  establishing that there is none, and the server SHALL NOT report `not-subsumed` in that case§
* §`$subsumes` SHALL reject an expression that is not valid under the MRCM rather than answering it§
* §The server SHALL return the display in the requested language, following the edition's language
  reference sets - see [Languages](languages.html)§
* §`$lookup` SHALL return the properties the SNOMED CT on FHIR page defines§, under the names it gives
  them (the module is `moduleId`):
  * §`property=*` SHALL return all of them - `parent`, `child`, the defining relationships,
    `effectiveTime`, `inactive`, `moduleId`, `sufficientlyDefined` and `semanticTag` - except the
    normal forms§ *(test: `snomed-lookup-all-properties`)*
  * §`normalForm` and `normalFormTerse` are computed, and SHALL be returned only when they are asked
    for by name§: not by default, and not for `property=*` *(test: `snomed-lookup-normal-form`)*
  * Transitive ancestors and descendants are not lookup properties; `parent` and `child` are the
    direct ones
  * §A concept's concrete values (strengths, counts, and string and boolean values) SHALL be returned as
    properties named by the attribute's concept id, with a value of the attribute's type: `valueString`
    for a string and `valueBoolean` for a boolean. A number SHALL be typed by the attribute's range in the
    MRCM: `valueDecimal` where the range is `dec(...)`, and `valueInteger` where it is `int(...)`. RF2
    writes both kinds the same way, so the value doesn't decide the type: `#4000` for a presentation
    strength numerator (a `dec()` attribute) is the decimal 4000, and `#1` for count of base of active
    ingredient (an `int()` attribute) is the integer 1. Only where the MRCM gives the attribute no range
    is a number with a decimal point a decimal, and one without an integer§
    *(test: `snomed-lookup-concrete`)*

##### Post-coordination: agreed scope

**Note:** The SNOMED Computable Languages Group (meeting of 19 October 2026, at the SNOMED International
business meetings) agreed the support that ecosystem servers are required to provide for post-coordinated
expressions. The full set is recorded here so that implementers know what is coming; the items marked
*(not yet tested)* are not yet enforced by the test cases, and will be added to the `snomed` suite as the
tests are written. Where they bear on the rules above, the rules above already say how the tests check
them.

§A server that supports SNOMED CT SHALL meet the minimum requirements§:

* §Servers SHALL check post-coordinated expressions against the MRCM in `$validate-code`§ (as described above)
* §Servers SHALL return a workable display for an expression when validating it: `$validate-code` on a valid
  expression SHALL return a `display` that a human can read§
* §Servers SHALL expand value sets that enumerate post-coordinated expressions explicitly§, returning the enumerated expressions in the expansion. §Any value set that does not say `expressions = false` admits post-coordinated expressions, and for such a value set the server MAY generate post-coordinated expressions in the expansion§, but is never required to: a server that returns only precoordinated concepts (and any expressions the value set enumerates) is conformant
* §Servers SHALL generate a normal form for an expression§ *(not yet tested: which normal form is still to be
  specified)*
* §Servers SHALL `$translate` to and from post-coordinated expressions, catering for the normal form§: §a map target or source that is written in a different but equivalent form SHALL still be matched§*
* §Servers SHALL correctly convert edition-specific concepts to the International Edition, producing a post-coordinated expression where the International Edition has no equivalent precoordinated concept. Such an expression SHALL use only concepts found in the International Edition§
* §Servers SHALL in `$subsumes`, correctly determine when one post-coordinated expression is subsumed by another, or by a precoordinated concept, by simple structural rules. The server SHALL NOT wrongly claim that expressions are or are not subsumed, and MAY (and generally SHOULD) answer that subsumption cannot be determined where the structural rules do not settle it§. Servers are not expected to base their subsumption reasoning on an OWL classifier (as described above)


#### LOINC

*(mode: `loinc`; suite: `loinc`)*

The LOINC tests depend on which LOINC release and accessory files the server has loaded. They are
written against LOINC 2.83, and every request names that version - `version` in `$lookup`,
`$subsumes` and `$validate-code` on the code system, `systemVersion` in `$validate-code` on a value set,
`system-version` in `$expand`, and the version of the source Coding in `$translate`. The behaviour tested covers the LOINC properties (`COMPONENT`,
`METHOD_TYP`, `ORDER_OBS`, `SCALE_TYP`, `CLASS`), `STATUS`, the parent/child hierarchy, answer lists,
parts, and the `answers-for` and `answer-list` filters.

Answer lists (as agreed with LOINC, [UP-645](https://jira.hl7.org/browse/UP-645)):

* §Servers SHALL support the implicit value set for an answer list, `http://loinc.org/vs/[LL code]`, in `$expand` and `$validate-code`§
* §Servers SHALL support the filter `answers-for` = code: all the answers (LA) in the answer list associated with the code, which is either the answer list itself (LL) or a LOINC term that has an associated answer list§
* §Servers SHALL support the filter `answer-list` = code: all the answer lists (LL) that the answer (LA) is in§
* The filter `LIST` = [LL code] is tx.fhir.org's own name for `answers-for` with an answer list code. tx.fhir.org only supports it for backwards compatibility, and the tests for it only run in `tx.fhir.org` mode. Other servers do not need to support it

Property values and property filters (this clarifies the [UTG LOINC page](https://terminology.hl7.org/LOINC.html), 
which lists the filter value for every property as `[string value]`):

* The value of a property filter is always a string, but what it means depends on the type of the property: 
  for a `code` (or `Coding`) property it is the code, and for a `string` property it is the string
* §The six LOINC axes - `COMPONENT`, `PROPERTY`, `TIME_ASPCT`, `SYSTEM`, `SCALE_TYP` and `METHOD_TYP` - SHALL be 
  `code` properties whose value is the LOINC Part code (e.g. `SCALE_TYP` = `LP7753-9`, not `Qn`), in `$lookup` and 
  in property filters§
* §Servers SHALL also accept the Part name as the filter value for an axis (e.g. `SCALE_TYP` = `Qn`)§. This is not 
  the correct value, but it is so widespread in existing value sets that all servers are required to support it
* §`CLASS` SHALL be a `string` property whose value is the class name (e.g. `PULM`), in `$lookup` and in property 
  filters§. §A server MAY also return the Part code for the class in `$lookup`, as a `partCode` part of the property§
  (an informal extension)
* §Servers SHALL also accept the Part code for the class as the value of a `CLASS` filter (e.g. `CLASS` = 
  `LP7840-4`)§, for the same reason

Hierarchy and implicit value sets:

* §Servers SHALL support the `ancestor` filter (`=` and `in`, the value a Part code) on the multi-axial hierarchy§:
  `ancestor` = X is every code X subsumes, transitively - terms and parts, but not X itself (it is the same set as
  `concept` `descendent-of` X). `in` is the union over the listed parts
* §Servers SHALL support LOINC's implicit value sets for the multi-axial hierarchy, `http://loinc.org/vs/[partcode]`§,
  which the [UTG LOINC page](https://terminology.hl7.org/LOINC.html) defines as a single include with the filter
  `ancestor` = `[partcode]`

#### UCUM

*(mode: `tx.fhir.org` at present; suite: `UCUM`)*

* §The server SHALL validate UCUM codes by the UCUM grammar§, not by a list
* §The server SHALL support the two special value sets: all UCUM codes, and the canonical units§. Note
  that the URL of the 'all codes' value set changed between R4 and R5
* §`$lookup` SHALL work for a UCUM expression§, including one carrying an annotation
* §`$subsumes` on UCUM SHALL report `equivalent` for two spellings of the same unit - a named derived
  unit and the expression it is defined as§, a unit with and without an annotation - and
  `not-subsumed` otherwise. UCUM has no hierarchy, so a scaled unit is not subsumed by the unit it
  scales, two units sharing a canonical unit but differing in magnitude are not related, and neither
  are two dimensionless units that differ only in magnitude
* §An invalid UCUM code in a `$subsumes` request SHALL produce an error§

#### Mime Types (BCP 13)

*(mode: `mimetypes`; suite: `mimetypes`)*

Media types have no hierarchy between types and subtypes, but parameters narrow a media type, and that
is what makes subsumption meaningful.

* §The server SHALL support the `base` filter, selecting by type (`text`) or by type and subtype
  (`text/plain`). Parameters on a code SHALL NOT stop it matching a base filter§
* §The server SHALL support the `registered` filter, selecting media types that are or are not in the
  IANA registry§
* §The code system cannot be expanded as a whole, and neither can a `base` filter or `registered=false`:
  those are unbounded, and the server SHALL answer `too-costly` rather than returning a partial
  expansion presented as complete. `registered=true` can be expanded, narrowed by a base filter, and
  SHALL be marked as an unclosed expansion§
* §`$subsumes` SHALL treat a media type carrying a parameter as subsumed by the same type without it,
  and a parameter set as subsumed by a superset of it. Media types are case-insensitive§
* Where a parameter has a default defined by its RFC, the bare form already carries that default. So
  `text/plain` and `text/plain; charset=us-ascii` are `equivalent`, and `text/plain` and
  `text/plain; charset=utf-8` are `not-subsumed` - the parameter contradicts the default rather than
  narrowing it
* §Where the server does not know a parameter, it cannot know whether the parameter narrows the type, and
  SHALL return an error rather than guessing - unless both codes carry the parameter identically, in
  which case it cannot affect the answer and SHALL NOT stop the server deciding§

#### IETF Language Codes (BCP 47)

*(mode: `tx.fhir.org` at present; suite: `langcodes`)*

* §The server SHALL validate tags against the IANA subtag registry, including the registry's Prefix
  rules: an extlang or variant may only follow the prefix its registration names§
* §Private-use ranges written in the registry as ranges (`QM..QZ`) SHALL be accepted§
* §Grandfathered tags are registered whole, and SHALL be validated whole - they do not decompose into
  subtags§
* §Tags are case-insensitive: a tag in the wrong case is valid, and the server SHALL return the
  canonical casing in `normalized-code` and note the difference§
* §`$subsumes` SHALL implement RFC 4647 extended filtering: a tag subsumes any tag that adds subtags to
  it, including where the added subtag sits between two the shorter tag names (`en-US` subsumes
  `en-Latn-US`)§. A grandfathered tag subsumes nothing
* §The server SHALL support the `language`, `region` and `script` filters§. An absent component does not
  match a fixed one: a tag with no region is not in a `region=US` value set, and a tag with no script
  is not in a `script=Latn` value set, even where that is the script the language is written in
* §A `language` filter is finite and SHALL be expandable (paged). A `region` filter alone is finite but far too large, and a `script` filter alone leaves the language open: both SHALL answer `too-costly`. Expanding all language codes SHALL return the common-languages base value set, marked as unclosed§

#### OMOP

*(mode: `omop`; suite: `omop`)*

The OMOP tests are based on a stable subset maintained for the ecosystem. Some servers support only
OMOP, and the tests are written so that they can.

* §The server SHALL validate OMOP codes as `code`+`system`, `Coding` and `CodeableConcept`, with and
  without a value set, and SHALL check both the display and the version§
* §`$lookup` SHALL work for standard OMOP concepts. A non-standard concept may be looked up or refused,
  depending on the server§
* §The server SHALL support value sets filtered by OMOP domain§
* Translating from OMOP to LOINC without naming a ConceptMap is optional - a server that is not willing
  to choose a map on the client's behalf is not required to

#### ICD-11

*(mode: `icd-11`; suite: `icd-11`)*

The ICD-11 tests assert correct FHIR behaviour rather than the behaviour of any particular server, and
[the ICD documentation](icd-11.html) explains each one. Three code systems are in play, each
with its own canonical: the Foundation (`http://id.who.int/icd/entity`), the MMS linearization
(`http://id.who.int/icd/release/11/mms`) and ICF (`http://id.who.int/icd/release/11/icf`).

* §The server SHALL support `$lookup` and `$validate-code` against each of the three, by code and by
  entity URI, including grouper concepts and residual categories§
* §`$lookup` SHALL echo `code` as it was asked for§. A request by entity URI gets the entity URI back;
  the normalised short form belongs in the `code` property
* §The server SHALL support ICD-11 post-coordination in both `$lookup` and `$validate-code`, including
  clustered and repeated axis values, and SHALL reject an invalid axis§
* §The server SHALL support expansion of the post-coordination scales, with `count`, `offset` and
  `filter`§
* §The server SHALL support language, and reject a language it does not have§
