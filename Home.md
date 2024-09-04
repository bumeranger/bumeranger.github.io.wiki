Guide to everything
===

[TOC] 

# SSH keys

```python
# Luo uusi ED25519-avainpari
ssh-keygen -t ed25519 -C "tähän avaimen tunniste kommentti"

# Tulosta avaimen julkinen osa
cat ~/.ssh/id_ed25519.pub
```

# Git

## Getting & Creating project
```bash=
git init #  Initialize a local Git repository

git clone # Create a local copy of a remote repository
```
## Basic Snapshotting
```python=
git status # Check status

git add [file-name] # Add file to the staging area

git add -A # Add all new and changed files to the staging area

git add . # Add everything to staging area

git commit -m "[commit message]" # Commit changes

git rm -r [file-name] # Remove a file or folder
```
## Branching & Merging
```python=
git branch # List branches (the asterisk denotes the current branch)

git branch -a # List all branches (local and remote)

git branch [branch name] # Create a new branch

git branch -d [branch name] # Delete a branch

git push origin --delete [branch name] # Delete a remote branch

git checkout -b [branch name] # Create a new branch and switch to it

git checkout -b [branch name] origin/[branch name] # Clone a remote branch and switch to it

git branch -m [old branch name] [new branch name] # Rename a local branch

git checkout [branch name] # Switch to a branch

git checkout - # Switch to the branch last checked out

git checkout -- [file-name.txt] # Discard changes to a file

git merge [branch name] # Merge a branch into the active branch

git merge [source branch] [target branch] # Merge a branch into a target branch

git stash # Stash changes in a dirty working directory

git stash clear # Remove all stashed entries
```
## Sharing & Updating Projects
```python=
git push origin [branch name] # Push a branch to your remote repository

git push -u origin [branch name] # Push changes to remote repository (and remember the branch)

git push # Push changes to remote repository (remembered branch)

git push origin --delete [branch name] # Delete a remote branch

git pull # Update local repository to the newest commit

git pull origin [branch name] # Pull changes from remote repository

git remote add origin ssh://git@github.com/[username]/[repository-name].git # Add a remote repository
    
git remote set-url origin ssh://git@github.com/[username]/[repository-name].git # Set a repository's origin branch to SSH
```
## Inspection & Comparison
```python=
git log	# View changes

git log --summary # View changes (detailed)

git log --oneline # View changes (briefly)

git diff [source branch] [target branch] # Preview changes before merging
```
# Gitlab

# Docker
To list available commands, either run docker with no parameters or execute docker help
## Base command
```shell
--config # /root/.docker Location of client config files

--context or -c # Name of the context to use to connect to the daemon (overrides DOCKER_HOST env var and default context set with docker context use)

--debug	or -D # Enable debug mode

--help # Print usage

--host or -H # Daemon socket to connect to

--log-level	or -l # info Set the logging level (debug, info, warn, error, fatal)

--tls # Use TLS; implied by --tlsverify
--tlscacert # /root/.docker/ca.pem Trust certs signed only by this CA

--tlscert		/root/.docker/cert.pem	Path to TLS certificate file
--tlskey		/root/.docker/key.pem	Path to TLS key file
--tlsverify			Use TLS and verify the remote
```
## Subcommands
```shell
attach # Attach local standard input, output, and error streams to a running container

build # Build an image from a Dockerfile

builder # Manage builds

checkpoint # Manage checkpoints

commit # Create a new image from a container's changes

config # Manage Swarm configs

container # Manage containers

context	# Manage contexts

cp # Copy files/folders between a container and the local filesystem

create # Create a new container

diff # Inspect changes to files or directories on a container's filesystem

events # Get real time events from the server

exec # Execute a command in a running container

export # Export a container's filesystem as a tar archive

history	# Show the history of an image

image # Manage images

images # List images

import # Import the contents from a tarball to create a filesystem image

info # Display system-wide information

inspect	# Return low-level information on Docker objects

kill # Kill one or more running containers

load # Load an image from a tar archive or STDIN

login # Log in to a registry

logout # Log out from a registry

logs # Fetch the logs of a container

manifest # Manage Docker image manifests and manifest lists

network	# Manage networks

node # Manage Swarm nodes

pause # Pause all processes within one or more containers

plugin # Manage plugins

port # List port mappings or a specific mapping for the container

ps # List containers

pull # Download an image from a registry

push # Upload an image to a registry

rename # Rename a container

restart	# Restart one or more containers

rm	# Remove one or more containers

rmi	# Remove one or more images

run	# Create and run a new container from an image

save # Save one or more images to a tar archive (streamed to STDOUT by default)

search	# Search Docker Hub for images

secret	# Manage Swarm secrets

service	# Manage Swarm services

stack	# Manage Swarm stacks

start	# Start one or more stopped containers

stats # Display a live stream of container(s) resource usage statistics

stop	# Stop one or more running containers

swarm	# Manage Swarm

system	# Manage Docker

tag	# Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE

top	# Display the running processes of a container

trust	# Manage trust on Docker images

unpause	# Unpause all processes within one or more containers

update	# Update configuration of one or more containers

version	# Show the Docker version information

volume	# Manage volumes

wait # Block until one or more containers stop, then print their exit codes
```
## Options
```shell
--config # string /root/.docker Location of client config files

-c, --context # string	 Name of the context to use to connect to the daemon (overrides DOCKER_HOST env var and default context set with docker context use)

-D, --debug # Enable debug mode

-H, --host # list Daemon socket to connect to

-l, --log-level # string info Set the logging level (debug, info, warn, error, fatal)

--tls # Use TLS; implied by --tlsverify

--tlscacert	# string /root/.docker/ca.pem Trust certs signed only by this CA
--tlscert # string /root/.docker/cert.pem Path to TLS certificate file

--tlskey # string /root/.docker/key.pem Path to TLS key file

--tlsverify # Use TLS and verify the remote
```
## Environment variables
```shell
DOCKER_API_VERSION # Override the negotiated API version to use for debugging (e.g. 1.19)

DOCKER_CERT_PATH # Location of your authentication keys. This variable is used both by the docker CLI and the dockerd daemon

DOCKER_CONFIG # The location of your client configuration files.

DOCKER_CONTENT_TRUST_SERVER # The URL of the Notary server to use. Defaults to the same URL as the registry.

DOCKER_CONTENT_TRUST # When set Docker uses notary to sign and verify images. Equates to --disable-content-trust=false for build, create, pull, push, run.

DOCKER_CONTEXT # Name of the docker context to use (overrides DOCKER_HOST env var and default context set with docker context use)

DOCKER_DEFAULT_PLATFORM # Default platform for commands that take the --platform flag.

DOCKER_HIDE_LEGACY_COMMANDS # When set, Docker hides "legacy" top-level commands (such as docker rm, and docker pull) in docker help output, and only Management commands per object-type (e.g., docker container) are printed. This may become the default in a future release.

DOCKER_HOST	# Daemon socket to connect to.

DOCKER_TLS # Enable TLS for connections made by the docker CLI (equivalent of the --tls command-line option). Set to a non-empty value to enable TLS. Note that TLS is enabled automatically if any of the other TLS options are set.

DOCKER_TLS_VERIFY # When set Docker uses TLS and verifies the remote. This variable is used both by the docker CLI and the dockerd daemon

BUILDKIT_PROGRESS # Set type of progress output (auto, plain, tty) when building with BuildKit backend. Use plain to show container output (default auto).

HTTP_PROXY # Proxy URL for HTTP requests unless overridden by NoProxy.

HTTPS_PROXY # Proxy URL for HTTPS requests unless overridden by NoProxy.

NO_PROXY # Comma-separated values specifying hosts that should be excluded from proxying.
```
# Visual Studio Code

# Python
https://www.python.org/
https://docs.python.org/3/
## Python style Guide
https://peps.python.org/pep-0008/
## Basics
### Math Operators
![](https://gitlab.dclabra.fi/wiki/uploads/upload_49b4e033394743d62f1ed04c76892164.png)
### Augmented Assigment Operators
![](https://gitlab.dclabra.fi/wiki/uploads/upload_961863a091b5f5de74db3305c0b4da24.png)
### Data types
![](https://gitlab.dclabra.fi/wiki/uploads/upload_d5445c2242605b75484cceeea9b94833.png)
### end Keyword
![](https://gitlab.dclabra.fi/wiki/uploads/upload_73c827151cb4a9011d3f8c997f549f1e.png)
### sep Keyword
![](https://gitlab.dclabra.fi/wiki/uploads/upload_d443cddd8c115d90b8c343f788391980.png)
## Functions
### Built-in Functions
| Function | Description |
| -------- | -------- |
| Text  s()| Return the absolute value of a number.
|aiter() | Return an asynchronous iterator for an asynchronous iterable.
|all() | Return True if all elements of the iterable are true.
|any() | Return True if any element of the iterable is true.
|ascii() | Return a string with a printable representation of an object.
|bin() | Convert an integer number to a binary string.
|bool() | Return a Boolean value.
|breakpoint() | Drops you into the debugger at the call site.
|bytearray() | Return a new array of bytes.
|bytes() | Return a new “bytes” object.
|callable() | Return True if the object argument is callable, False if not.
|chr() | Return the string representing a character.
|classmethod() | Transform a method into a class method.
|compile() | Compile the source into a code or AST object.
|complex() | Return a complex number with the value real + imag*1j.
|delattr() | Deletes the named attribute, provided the object allows it.
|dict()	| Create a new dictionary.
|dir() |Return the list of names in the current local scope.
|divmod() | Return a pair of numbers consisting of their quotient and remainder.
|enumerate() | Return an enumerate object.
|eval() | Evaluates and executes an expression.
|exec() | This function supports dynamic execution of Python code.
|filter() | Construct an iterator from an iterable and returns true.
|float() | Return a floating point number from a number or string.
|format() | Convert a value to a “formatted” representation.
|frozenset() | Return a new frozenset object.
|getattr() | Return the value of the named attribute of object.
|globals() | Return the dictionary implementing the current module namespace.
|hasattr() | True if the string is the name of one of the object’s attributes.
|hash() | Return the hash value of the object.
|help() |Invoke the built-in help system.
|hex()	|Convert an integer number to a lowercase hexadecimal string.
|id()	|Return the “identity” of an object.
|input()	|This function takes an input and converts it into a string.
|int()	|Return an integer object constructed from a number or string.
|isinstance()|	Return True if the object argument is an instance of an object.
|issubclass()|	Return True if class is a subclass of classinfo.
|iter()	|Return an iterator object.
|len()|	Return the length (the number of items) of an object.
|list()|	Rather than being a function, list is a mutable sequence type.
|locals()|	Update and return a dictionary with the current local symbol table.
|map()|	Return an iterator that applies function to every item of iterable.
|max()|	Return the largest item in an iterable.
|min()|	Return the smallest item in an iterable.
|next()|	Retrieve the next item from the iterator.
|object()|	Return a new featureless object.
|oct()|	Convert an integer number to an octal string.
|open()|	Open file and return a corresponding file object.
|ord()|	Return an integer representing the Unicode code point of a character.
|pow()|	Return base to the power exp.
|print()|	Print objects to the text stream file.
|property()|	Return a property attribute.
|repr()|	Return a string containing a printable representation of an object.
|reversed()|	Return a reverse iterator.
|round()|	Return number rounded to ndigits precision after the decimal point.
|set()|	Return a new set object.
|setattr()|	This is the counterpart of getattr().
|slice()|	Return a sliced object representing a set of indices.
|sorted()|	Return a new sorted list from the items in iterable.
|staticmethod()|	Transform a method into a static method.
|str()|	Return a str version of object.
|sum()|	Sums start and the items of an iterable.
|super()|	Return a proxy object that delegates method calls to a parent or sibling.
|tuple()|	Rather than being a function, is actually an immutable sequence type.
|type()|	Return the type of an object.
|vars()|	Return the dict attribute for any other object with a dict attribute.
|zip()|	Iterate over several iterables in parallel.
|import()|	This function is invoked by the import statement.
### List, Tuple & Dictionary
The key difference between tuples and lists is that, while tuples are immutable objects, lists are mutable. This means that tuples cannot be changed while the lists can be modified. Tuples are more memory efficient than the lists.
```python
list = [ ]

tuple = ( )

dictionary = { }
```
## Strings
### Escape characters
![](https://gitlab.dclabra.fi/wiki/uploads/upload_e5ef6c90e66c55bbd1ffbbf915b3d817.png)
### Indexing
![](https://gitlab.dclabra.fi/wiki/uploads/upload_b4efdf98b1342badf5c3eefb295d979a.png)
### isX string
![](https://gitlab.dclabra.fi/wiki/uploads/upload_714b10b598747d65fed23fae138fd716.png)
### Number formatting table
![](https://gitlab.dclabra.fi/wiki/uploads/upload_fbb586dddd010cd4a15242e671fcc0a8.png)
## Regular expression
A regular expression (shortened as regex [...]) is a sequence of characters that specifies a search pattern in text. [...] used by string-searching algorithms for "find" or "find and replace" operations on strings, or for input validation.
### Regex symbols
![](https://gitlab.dclabra.fi/wiki/uploads/upload_6296903074424bfd06c0b288afa00b9b.png)
## JSON
JSON stands for JavaScript Object Notation and is a lightweight format for storing and transporting data. Json is often used when data is sent from a server to a web page.
![](https://gitlab.dclabra.fi/wiki/uploads/upload_7e0a98e06e1f89265ee378b5763e77df.png)
## YAML
Compared to JSON, YAML allows a much better human maintainability and gives ability to add comments. It is a convenient choice for configuration files where a human will have to edit.

There are two main libraries allowing to access to YAML files:

PyYaml
Ruamel.yaml
Install them using pip install in your virtual environment.

The first one is easier to use but the second one, Ruamel, implements much better the YAML specification, and allow for example to modify a YAML content without altering comments.
## Anyconfig
Anyconfig is a very handy package, allowing to abstract completely the underlying configuration file format. It allows to load a Python dictionary from JSON, YAML, TOML, and so on.
## Logging
![](https://gitlab.dclabra.fi/wiki/uploads/upload_c5f60ff9a8fe242fbc16863eb5383a27.png)
## Args and Kwargs
*args and **kwargs allow you to pass an undefined number of arguments and keywords when calling a function.

You can access the arguments through the args variable:
![](https://gitlab.dclabra.fi/wiki/uploads/upload_d595f6d64a88b68416623588da27c2f4.png)
Keywords are accessed through the kwargs variable:
![](https://gitlab.dclabra.fi/wiki/uploads/upload_75e1408ad83a49ffe45ca33491bffb77.png)
## Pylint
https://docs.pylint.org/features.html

# AI
https://chat.openai.com/
https://bard.google.com/chat
## Bayesin kaava
Bayesin kaavan yleinen muoto on seuraava:

P(A|B) = (P(B|A) * P(A)) / P(B)

Tässä kaavassa:

* P(A|B) edustaa ehdollista todennäköisyyttä, eli todennäköisyyttä tapahtumalle A annetun, että tapahtuma B on jo tapahtunut.
* 
* P(B|A) on ehdollinen todennäköisyys, joka kuvaa todennäköisyyttä, että B tapahtuu annetun A:n tapahtumisen.
* 
* P(A) on A:n itsenäinen todennäköisyys, eli todennäköisyys, että A tapahtuu ilman mitään ehtoja.
* 
* P(B) on B:n itsenäinen todennäköisyys, eli todennäköisyys, että B tapahtuu ilman mitään ehtoja.

Bayesin kaava mahdollistaa epävarmuuden käsittelyn ja päätöksenteon tilanteissa, joissa on tarpeen päivittää ennustetta tai todennäköisyyksiä uuden informaation perusteella. Se on erityisen hyödyllinen tilanteissa, joissa meillä on ennakkotietoa (P(A)), mutta haluamme päivittää tätä tietoa uusella näytteellä (P(B|A)) ja samalla ottaa huomioon uuden näytteen itsenäisen todennäköisyyden (P(B)).
### Luokittelu

1. heikko tai kapea tekoäly (engl. weak/narrow AI)
2. vahva tai yleinen tekoäly (engl. general/strong AI)
3. ”superälykäs” tekoäly (engl. super AI).

### Rajoitteita

1. koulutusaineisto
2. arkkitehtuuri
3. tulkintatavat
4. satunnaisuus

## Machine learning

* Supervised learning – Kehittäjillä on jo valmiiksi tiedossa, mihin lopputulokseen tekoälymallin halutaan datan perusteella päätyvän. 

* Reinforcement learning – Tekoälymalli ja ympäristö ovat jatkuvassa vuorovaikutuksessa, ja ympäristöä tulkitseva toimija pitää kirjaa siitä, kuinka hyvin mallin tuottama sisältö vastaa todellisuutta. 

* Unsupervised learning – Ohjaamattomassa oppimisessa tekoälymallit muodostuvat koneellisesti havaintojen perusteella. Selkein ero ohjattuun oppimiseen on se, että käytettävissä olevan datan, eli aineiston, luokkia ei tunneta ennalta. Käytännössä tekoälyä ”kouluttavan” ihmisen rooli on siis tässä algoritmiluokassa kaikkein pienin.

## Deep Learning

## Neural Networks

## Deepfake

# Fullstack Open
https://fullstackopen.com/
https://react.dev/
https://angularjs.org/
https://nodejs.org/en
https://mermaid.js.org/

## Palautus sovellus
https://studies.cs.helsinki.fi/stats/courses/fullstackopen
## Document object model = DOM
Document Object Model eli DOM on ohjelmointirajapinta eli API, joka mahdollistaa selaimessa esitettävien web-sivuja vastaavien elementtipuiden muokkaamisen ohjelmallisesti.
## HTML - Structuring the web
```htmlmixed
<!DOCTYPE html> — doctype. It is a required preamble.

<!-- comment -->
```
![](https://gitlab.dclabra.fi/wiki/uploads/upload_281a41450f98b04c6271c27074f3f6ac.png)
![](https://gitlab.dclabra.fi/wiki/uploads/upload_73af45e38a51e93e704ca06a6a51a08c.png)
### Elements
Elements have start and closing tag
```htmlembedded
<html></html> Root element. <html lang="en-US"> can also include the lang attribute.
    
<head></head> This contains all the content that you dont want to show.
    
<meta charset="utf-8"> Sets the character set your document should use to UTF-8.
    
<meta name="viewport" content="width=device-width"> Ensures the page renders at the width of viewport
    
<title></title> This sets the title of your page.
    
<body></body> This contains all the content that you want to show.
```
### Void elements
Void elements only have a start tag
```htmlembedded
<area>
<base>
<br>
<col>
<embed>
<hr>
<img src="images/firefox-icon.png" alt="FF icon" />
<input>
<link>
<meta>
<param> Deprecated
<source>
<track>
<wbr>
```
### Marking up text

#### Headings
```htmlembedded
<!-- 4 heading levels: -->
<h1>My main title</h1>
<h2>My top level heading</h2>
<h3>My subheading</h3>
<h4>My sub-subheading</h4>
```
#### Paragraphs
```htmlmixed
<p>This is a single paragraph</p>
```
#### Lists
A lot of the web's content is lists and HTML has special elements for these. Marking up lists always consists of at least 2 elements. The most common list types are ordered and unordered lists:
* Unordered list < ul >
* Ordered list < ol >
#### Links
```htmlembedded
<a href="https://www.mozilla.org/en-US/about/manifesto/">
  Mozilla Manifesto
</a>
```
### Forms
All forms start with a < form > element, like this:
```htmlmixed
<form action="/my-handling-form-page" method="post">…</form>
```
* The action attribute defines the location (URL) where the form's collected data should be sent when it is submitted.
* The method attribute defines which HTTP method to send the data with (usually get or post).

### Mermaid
https://mermaid.live/
https://mermaid.js.org/#/

![](https://gitlab.dclabra.fi/wiki/uploads/upload_f1777024111951918ffe3aa16f31bbd1.png)
### GeoJSON
![](https://gitlab.dclabra.fi/wiki/uploads/upload_16a51beb8945568bd167fb9111da2911.png)
### TopoJSON
![](https://gitlab.dclabra.fi/wiki/uploads/upload_734a2563ba1aa6129319a4a4495ec452.png)
![](https://gitlab.dclabra.fi/wiki/uploads/upload_f118cd91c5baf5cf2e939fd2cb964790.png)
### STL 3D models
![](https://gitlab.dclabra.fi/wiki/uploads/upload_712e00a9e31c696909f2f7bec6c060ff.png)
![](https://gitlab.dclabra.fi/wiki/uploads/upload_c729551b335b6e6bcee80e35a4b21d8c.png)
## CSS - Styling the web
Anything in CSS between /* and */ is a CSS comment. The browser ignores comments as it renders the code. 
![](https://gitlab.dclabra.fi/wiki/uploads/upload_1bee58a6573e8a02c45c9913052770ca.png)

## JavaScript - Dynamic client-side scripting

## HTTP status codes

### 1xx informational response
The request was received, continuing process.

* 100 Continue
* 101 Switching Protocols
* 102 Processing (WebDAV; RFC 2518)
* 103 Early Hints (RFC 8297)

### 2xx successful
The request was successfully received, understood, and accepted.

* 200 OK
* 201 Created
* 202 Accepted
* 203 Non-Authoritative Information (since HTTP/1.1)
* 204 No Content
* 205 Reset Content
* 206 Partial Content
* 207 Multi-Status (WebDAV; RFC 4918)
* 208 Already Reported (WebDAV; RFC 5842)
* 226 IM Used (RFC 3229)

### 3xx redirection
Further action needs to be taken in order to complete the request.

* 300 Multiple Choices
* 301 Moved Permanently
* 302 Found (Previously "Moved temporarily")
* 303 See Other (since HTTP/1.1)
* 304 Not Modified
* 305 Use Proxy (since HTTP/1.1)
* 306 Switch Proxy
* 307 Temporary Redirect (since HTTP/1.1)
* 308 Permanent Redirect

### 4xx client error
The request contains bad syntax or cannot be fulfilled.

* 400 Bad Request
* 401 Unauthorized
* 402 Payment Required
* 403 Forbidden
* 404 Not Found
* 405 Method Not Allowed
* 406 Not Acceptable
* 407 Proxy Authentication Required
* 408 Request Timeout
* 409 Conflict
* 410 Gone
* 411 Length Required
* 412 Precondition Failed
* 413 Payload Too Large
* 414 URI Too Long
* 415 Unsupported Media Type
* 416 Range Not Satisfiable
* 417 Expectation Failed
* 418 I'm a teapot (RFC 2324, RFC 7168)
* 421 Misdirected Request
* 422 Unprocessable Entity
* 423 Locked (WebDAV; RFC 4918)
* 424 Failed Dependency (WebDAV; RFC 4918)
* 425 Too Early (RFC 8470)
* 426 Upgrade Required
* 428 Precondition Required (RFC 6585)
* 429 Too Many Requests (RFC 6585)
* 431 Request Header Fields Too Large (RFC 6585)
* 451 Unavailable For Legal Reasons (RFC 7725)

### 5xx server error
The server failed to fulfil an apparently valid request.

* 500 Internal Server Error
* 501 Not Implemented
* 502 Bad Gateway
* 503 Service Unavailable
* 504 Gateway Timeout
* 505 HTTP Version Not Supported
* 506 Variant Also Negotiates (RFC 2295)
* 507 Insufficient Storage (WebDAV; RFC 4918)
* 508 Loop Detected (WebDAV; RFC 5842)
* 510 Not Extended (RFC 2774)
* 511 Network Authentication Required (RFC 6585)

### Unofficial codes
Following codes are not specified by any standard.

* 218 This is fine (Apache HTTP Server)
* 419 Page Expired (Laravel Framework)
* 420 Method Failure (Spring Framework)
* 420 Enhance Your Calm (Twitter)
* 430 Request Header Fields Too Large (Shopify)
* 450 Blocked by Windows Parental Controls (Microsoft)
* 498 Invalid Token (Esri)
* 499 Token Required (Esri)
* 509 Bandwidth Limit Exceeded (Apache Web Server/cPanel)
* 529 Site is overloaded
* 530 Site is frozen
* 598 (Informal convention) Network read timeout error
* 599 Network Connect Timeout Error

### Internet Information Services
(IIS) 4xx error space to signal errors with the client's request.

* 440 Login Time-out
* 449 Retry With
* 451 Redirect

### nginx
Expands the 4xx error space to signal issues with the client's request.

* 444 No Response
* 494 Request header too large
* 495 SSL Certificate Error
* 496 SSL Certificate Required
* 497 HTTP Request Sent to HTTPS Port
* 499 Client Closed Request

### Cloudflare
Expands the 5xx series of errors space to signal issues with the origin server.

* 520 Web Server Returned an Unknown Error
* 521 Web Server Is Down
* 522 Connection Timed Out
* 523 Origin Is Unreachable
* 524 A Timeout Occurred
* 525 SSL Handshake Failed
* 526 Invalid SSL Certificate
* 527 Railgun Error
* 530 Is returned along with a 1xxx error.

### AWS Elastic Load Balancing
Amazon Web Services' Elastic Load Balancing adds a few custom return codes to signal issues either with the client request or with the origin server.

* 460 Client closed the connection with the load balancer before the idle timeout period elapsed. 
* 463 The load balancer received an X-Forwarded-For request header with more than 30 IP addresses.
* 464 Incompatible protocol versions between Client and Origin server.
* 561 Unauthorized

## React
https://v3.vitejs.dev/
https://babeljs.io/
https://react.dev/learn/writing-markup-with-jsx

how to start software
```bash
npm run dev
```
Reactilla ohjelmoitaessa yleensä kaikki renderöitävä sisältö määritellään Reactin komponenttien avulla

### ECMAScript 6

http://es6-features.org/#Constants

# Supercomputers
