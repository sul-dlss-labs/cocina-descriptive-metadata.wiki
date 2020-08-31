# Introduction to COCINA
The COCINA data model will structure all forms of metadata (technical, content, access, etc.) in the next generation Stanford Digital Repository. Systems will transition incrementally off of the current backend, Fedora 3 and its internal data model, into the new COCINA model. ETDs have already made the change, with the new self-deposit app (replacing Hydrus) upcoming.

The COCINA model is described fully in an [Open API spec](https://github.com/sul-dlss/cocina-models/blob/master/openapi.yml).

# The COCINA descriptive metadata model
Descriptive metadata comprises one piece of the overall COCINA data model. It encompasses metadata whose primary purpose is to facilitate discovery and display.

## Design principles
**1. Practice schema neutrality.**
The data model supports generating metadata compliant with various schemas and serializations as needed, without committing to any single standard for its internal structure. This enables the support of multiple schemas that may not be mappable to each other, such as MODS and DataCite. It also allows for the adoption of additional metadata schemas not currently in use, without having to rewrite the model.

**2. Be flexible, easily extensible, and sustainable over time.**
SDR descriptive metadata is used for a variety of purposes, which may have very different data needs (the broad discovery of SearchWorks versus the curated focus of Spotlight, for example). A flexible model better accommodates this range of uses. Planning for extensibility will also allow the data model to adapt to changing and new systems with additional data needs.

**3. Minimize pressure on application code to modify data.**
Shared metadata schemas such as MODS generally have a single standard for how to represent specific data elements, which cannot support all of the diverse applications of SDR metadata. The code within the application itself then has the task of modifying the source data to make it fit for use, resulting in data representations being hard-coded within systems rather than transparently drawn from the data as stored. Moving modes of representing data out of the code and into the data model grants more control to metadata creators over how their data ultimately appears on different platforms.

**4. Reduce data warping.**
A metadata model that cannot in its standard usage support the desired results in user-facing systems often results in the creation of metadata that is adapted for the given circumstance but which departs from the standard in undocumented ways. This may cause problems with how the data functions in other systems, and create difficulties for future data migration. By enabling the representation of metadata in multiple forms rather than conforming to a single standard, the COCINA descriptive model reduces the need for data contortions to produce the desired results.

**5. Provide data fit for use.**
Discovery systems depend on appropriate data to support their function. The data model should be able to provide that data at the necessary level of granularity, using particular vocabularies, and structured in a way systems can easily parse.
