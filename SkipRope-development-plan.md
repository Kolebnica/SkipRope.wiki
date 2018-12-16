# Services

List of SkipRope microservices. While things may change while streaming service is being developed, this document should lay down general direction of how things should be developed.

Explanations:
- **CRUD**: GET (by id), GET (all), POST (create), PUT (update), DELETE (delete). Optional GETs can also be added (by attribute, i.e. username).

## _Frontend_

_Service for serving nice user experience when using SkipRope streaming service._

Frontend is the connection between user and services. It can connect to any service to perform some operation.

## UserService

_Service for user registration, login and account management._

This services has endpoints for user registration, user login and remaining CRUD operations for User entity.

**Entities:** User

**Endpoints:** 
- POST /login
- POST /register
- !CRUD /users


## ProfileService

_Service for profile management._

This service contains endpoints for managing user profiles and user's playlists. Each user has exactly one profile, where **user.id == profile.id**. Profile contains list of user's playlists.

**Entities:** Profile, Playlist

**Endpoints:**
- !CRUD /profile
- !CRUD /playlist

## NotificationService

_Service for notification generating and management._

    // TODO


## UploadService

_Service for uploading songs._

This service takes care for uploading songs - storing them into proper storage. Service does not operate with song entities directly, but only provides URL for accessing uploaded content.

**Endpoints:**
- POST /upload

## StreamService

_Service for streaming songs._

Service for accessing song files/content and streaming it. Given the song id, this service returns the content (i.e. mp3 file).

**Endpoints:**
- GET /stream/:songid:


## LibraryService

_Service for library management._

Each user has it's own library that contains songs they created (uploaded). Users can create albums and assign songs to these albums (a song can be in one or in no album). Users can edit songs' and albums' attributes after they uploaded them.

This service is also used to get an information about a song, album, or artist. 

Note that **library =/= profile**. Libraries are for creators, and profiles are for everyone.

**Entities:** Song, Album, Artist

**Endpoints:**
- !CRUD /song
- !CRUD /album
- !CRUD /artist

# Entities

## User

_Contains user login data and some user-related attributes._

    id, username, password, email

## Profile

_Contains user's playlists and public profile name._

    id, name, playlists[]

## Playlist

_Contains list of songs on the playlist._

    id, profile_id, title, description, created, updated, song_list[]

## Song

_Contains data about a song._ Artist and Album ids are not necessary. If artist is not specified, it should show user's profile name. If album is not specified, there should be a "default album" for each user that lists un-albumed songs.

It also containes stream id (to match stream data in stream entity)

    id, stream_id, artist_id, album_id, title, genre, ...

## Stream
_Containes actual song data._

    stream_id, data

## Album

_Contains data about an album._

    id, title, artist_id, release_year, ...

## Artist

_Contains data about an artist._

    id, creative_name, full_name,

## Notification

    // TODO


# Sample use case


Visitor of the streaming website can see a list of songs (**Frontend uses ???** to get a list of songs/albums/etc).

Visitor can immediately listen to songs (**Frontend uses StreamService**).

Visitor can register and login to website (**Frontend uses UserService**, **UserService uses ProfileService**).

Once logged in, user can create a playlist and add/remove songs from their playists (**Frontend uses ProfileService**).

Users can upload songs by adding a new song (**Frontend uses LibraryService**, **LibraryService uses UploadService**).

Users can manage their uploaded songs (**Frontend uses LibraryService**).

Users can see other users' profiles and their playlist (**Frontend uses ProfileService**, **ProfileService uses LibraryService** to gather information about songs on the playlists).

