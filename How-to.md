<!-- markdownlint-disable MD002 -->
<!-- markdownlint-disable MD041 -->

<!-- spell-checker:ignore fxprofile -->

#### Table of content

- [How to create containers?](#user-content-creating-containers)
- [How to use headless containers?](#user-content-using-headless-containers)
- [How to override VNC password?](#user-content-overriding-vnc-password)
- [How to override VNC resolution?](#user-content-overriding-vnc-resolution)
- [How to override VNC user?](#user-content-overriding-vnc-user)
- [How to override VNC blacklist parameters?](#user-content-overriding-vnc-blacklist-parameters)
- [How to use pre-configured Firefox profiles?](#user-content-using-pre-configured-firefox-profiles)

## Creating containers

Created containers will run under the privileged **root** user by default.

The following container will listen on the host's **TCP** ports **25901** (VNC) and **26901** (noVNC):

    docker run -d -p 25901:5901 -p 26901:6901 accetto/ubuntu-vnc-xfce-firefox-default

The following container wil create or re-use the local named volume **my\_Downloads** mounted as `/home/headless/Downloads`. The container will be accessible through the same **TCP** ports as the one above:

    docker run -d -p 25901:5901 -p 26901:6901 -v my_Downloads:/home/headless/Downloads accetto/ubuntu-vnc-xfce-firefox-default

or using the newer syntax with **--mount** flag:

    docker run -d -p 25901:5901 -p 26901:6901 --mount source=my_Downloads,target=/home/headless/Downloads accetto/ubuntu-vnc-xfce-firefox-default

[TOC](#user-content-table-of-content)

## Using headless containers

There are two ways, how to use the created headless containers. Note that the default **VNC user** password is **headless**.

### Over VNC

To be able to use the containers over **VNC**, a **VNC Viewer** is needed (e.g. [TigerVNC][tigervnc] or [TightVNC][tightvnc]).

The VNC Viewer should connect to the host running the container, pointing to the host's TCP port mapped to the container's TCP port **5901**.

For example, if the container has been created on the host called `mynas` using the parameters described above, the VNC Viewer should connect to `mynas:25901`.

### Over noVNC

To be able to use the containers over [noVNC][novnc], an HTML5 capable web browser is needed. It actually means, that any current web browser can be used.

The browser should navigate to the host running the container, pointing to the host's TCP port mapped to the container's TCP port **6901**.

However, since the version **1.2.0** the containers offer two [noVNC][novnc] clients. Additionally to the previously available **lite** client there is also the **full** client with more features. The connection URL differs slightly in both cases. To make it easier, a simple startup page is implemented.

If the container have been created on the host called `mynas` using the parameters described above, then the web browser should navigate to `http://mynas:26901`.

The startup page will show two hyperlinks pointing to the both noVNC clients:

- `http://mynas:26901/vnc_lite.html`
- `http://mynas:26901/vnc.html`

It's also possible to provide the password through the links:

- `http://mynas:26901/vnc_lite.html?password=headless`
- `http://mynas:26901/vnc.html?password=headless`

[TOC](#user-content-table-of-content)

## Overriding VNC password

The default VNC password is **headless**. To change it for a new container, simply provide its value through the environment variable **VNC_PW**:

> docker run -d -P **-e VNC_PW=newpassword** accetto/ubuntu-vnc-xfce-firefox-default

It's also possible to change the default VNC password for a new image using the build argument **VNC_PW**.

[TOC](#user-content-table-of-content)

## Overriding VNC resolution

The default VNC resolution is set to **1024x768** pixels. To change it for a new container, simply provide the new value through the environment variable **VNC\_RESOLUTION**:

> docker run -d -P **-e VNC_RESOLUTION=1360x768** accetto/ubuntu-vnc-xfce-firefox-default

[TOC](#user-content-table-of-content)

## Overriding VNC user

To run a new container under a non-root user **2017:2000**, use the **user** parameter of the docker **run** command:

> docker run -d -P **--user 2017:2000** accetto/ubuntu-vnc-xfce-firefox-default

There will be some user limitations inside the container because the actual user account is not created this way. Depending on the use case, it could be seen as an advantage or a disadvantage.

Note that in this case the user must be specified numerically (as **uid** or **uid:gid**).

The **root** user on the other hand can be specified numerically or by its name (as **0**, **0:0**, **root** or **root:root**) and it will not be limited in any way:

>docker run -d -P **--user root** accetto/ubuntu-vnc-xfce-firefox-default

Again, depending on the use case, running a container under the privileged **root** user could be seen as an advantage or a disadvantage. In any case, potential security risks should be carefully assessed.

[TOC](#user-content-table-of-content)

## Overriding VNC blacklist parameters

The VNC parameters **BlacklistTimeout** and **BlacklistThreshold** are configurable through the build arguments **ARG_BLACKLIST_TIMEOUT**/**ARG_BLACKLIST_THRESHOLD** and environment variables **BLACKLIST_TIMEOUT**/**BLACKLIST_THRESHOLD**. Their original default values have been:

```ini
BlacklistTimeout = 10
BlacklistThreshold = 5
```

 However, since the version **1.1.3** they are set to the following values:

```ini
BlacklistTimeout = 0
BlacklistThreshold = 20
```

It effectively disables the built-in VNC blacklisting, mitigating the VNC connection problem "Too many security failures".

The original default values can be restored using the following command:

> docker run -d -P **-e BLACKLIST_TIMEOUT=10 -e BLACKLIST_THRESHOLD=5** accetto/ubuntu-vnc-xfce-firefox-default

[TOC](#user-content-table-of-content)

## Using pre-configured Firefox profiles

Containers created from the images with Firefox ([accetto/ubuntu-vnc-xfce-firefox-default][accetto-docker-ubuntu-vnc-xfce-firefox-default] or [accetto/ubuntu-vnc-xfce-firefox-plus][accetto-docker-ubuntu-vnc-xfce-firefox-plus]) can make use of the mounting point **/home/headless/.mozilla** and mount volumes on it.

Both **named volumes** and **bind mounts** can be used. [Docker documentation][docker-doc-managing-data] explains the difference.

Firefox profiles on volumes of both kinds will survive container destruction.

Using **named volumes** is simpler, because they are managed by Docker itself.

The following container uses the named volume **my_Firefox** for the Firefox profile:

    docker run -d -p 25901:5901 -p 26901:6901 --mount source=my_Firefox,target=/home/headless/.mozilla accetto/ubuntu-vnc-xfce-firefox-default

This way is the best, if the profile will be created as new and then configured using the Firefox browser itself. However, pre-loading profiles on named volumes could be complicated, because they are not intended to be modified from outside.

If you want to use an already existing Firefox profile, then it's easier to use **bind mounts**. However, managing the access permissions could more complicated.

The following container uses the host's folder **/share/homes/joe/fxprofile** for the Firefox profile:

    docker run -d -P -v /share/homes/joe/fxprofile:/home/headless/.mozilla accetto/ubuntu-vnc-xfce-firefox-default

The host's profile folder can already be pre-loaded with some pre-configured Firefox profile data, or the default profile created during the first Firefox run can be overwritten afterwards.

Make sure that the container has the correct access permissions to the volume folder.

Be aware that the folder **/share/homes/joe/fxprofile** will be created if it hasn't existed yet. In that case it will belong to the **local host user account creating the container**. The access permissions to the volume folder must be adjusted afterwards, making sure that the user **headless:headless** from **inside the container** gets writing permissions to the folder. Otherwise Firefox fails to start ("Profile Missing" message). Note also that the volume folder will not be removed automatically after destroying the container.

[TOC](#user-content-table-of-content)

<!-- References -->
<!-- spell-checker:disable -->

[accetto-docker-ubuntu-vnc-xfce-firefox-default]: https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-firefox-default/
[accetto-docker-ubuntu-vnc-xfce-firefox-plus]: https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-firefox-plus/

[docker-doc-managing-data]: https://docs.docker.com/storage/

[firefox]: https://www.mozilla.org
[xfce]: http://www.xfce.org
[tigervnc]: http://tigervnc.org
[novnc]: https://github.com/kanaka/noVNC
[leafpad]: https://en.wikipedia.org/wiki/Leafpad
[tightvnc]: http://www.tightvnc.com
