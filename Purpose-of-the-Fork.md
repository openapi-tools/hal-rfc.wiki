The purpose of the forked hal-rfc is to hopefully add the temporal aspect into the HAL specification or understand why it is not necessary to add.

The aim to be able to inform clients/consumers of a given service using ´application/hal+json´ when was the last time this service checked the links in the ´_links´ section. This informs how old the individual link information is and the newest ´seen´ in a link collection would indicate the last time the links was checked as being still relevant.

Why is this interesting? The idea is that it actually allows the client/consumer to decide whether it wants to check the link or not, it is similar to the relation between ´_links´ and ´_embedded´defined in the Hypertext Cache Pattern, which allows the client to get the linked resource directly if the client/consumer desires to do so.

The inclusion of the ´seen´attribute seems to be a relative simple way to allow the client to decide itself, whether to check for the validity of links in the link collection or just show "what was the actual collection at time t", as it is right now the client/consumer does not know how old the link collection is and can therefore not be sure how old information is presented to e.g. a user.    

We have included that attribute in the [Jackson Data Mapper](https://github.com/openapi-tools/jackson-dataformat-hal/blob/d40174f3dd8b3bfc54b0451ed64eb3dd60da5278/src/main/java/io/openapitools/jackson/dataformat/hal/HALLink.java#L81) in order to enable the temporal aspects.

Please comment if you can improve the text and let us figure out if this is an appropriate way to solve this temporal aspect.