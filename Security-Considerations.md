
Adipisici needs to support authenticated endpoints for administrative operations, and needs to be robust against many types of malicious attacks.

High Priority Attack Vectors:
===
This is a list in progress

**XSS Attacks**

Data stored in the database should be properly escaped to prevent unwanted code executions. Data fields will often be used to fill templates on the front end of applications, and so injection attacks are likely. 

At present time it is possible for the user to implement defenses against xss as:

```` javascript
// Upsert blog post
website.server.createEndpoint( 'put', '/blog/:blog_url', function(request ) {
    return website.format( 'project', request.body ).then( function( entry ) {
        if ( CHECK_IS_SAFE( entry ) ) {
            website.database.upsert( 'project', { url : request.params.blog_url }, entry );
        }
        else {
            // Handle unsafe cases
        }
    } ) ;
} );
````
or 
```` javascript
// Upsert blog post
website.server.createEndpoint( 'put', '/blog/:blog_url', function(request ) {
    return website.format( 'project', request.body ).then( function( entry ) {
        entry = MAKE_SAFE( entry );
        website.database.upsert( 'project', { url : request.params.blog_url }, entry );
    } ) ;
} );
````

The functionality to automatically escape unsafe characters should be built into `adipisici.format()`, and the behavior for this should be established during data-modelling with fields such as:

`allow_code`
 * defaults to: false
 * possible values: true, false, HTML

Good resources:
 * https://paragonie.com/blog/2015/06/preventing-xss-vulnerabilities-in-php-everything-you-need-know

**CSRF Attacks**

This gets complicated because Adipisici applications are partially distributed, with a seperate server between layers. Typically the `Same-Site` cookie header is strong defense against CSRF, but it may block our core functionality. Some more thought should go into this one.

Authorized client applications must be able to generate anti-forgery tokens, which shall be required for authenticated endpoints.

Some responsibility will also be on the user. We must encourage Get requests to be side-effect free. If the user puts side effects into get requests, we may not be able to protect them. Perhaps this could be detected, or enforced by refactoring MonGodly and restricting Get endpoints to read operations.

Good resources:
 * https://github.com/expressjs/csurf may be useful for generating proper anti-forgery tokens

**Session Hijacking**

We just need strongly random session IDs stored in cookies. Any XSS vulnerabilities (reflected, or persistent) will create potential for Session Hijacking.

**Web Cache Deception Attacks**

Caching rules must be based on HTTP caching headers, not file extensions. This should only affect users with some pretty janky routing rules anyways.

Good Resources:
 * http://omergil.blogspot.co.il/2017/02/web-cache-deception-attack.html?m=1