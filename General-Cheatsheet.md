### General Cheatsheet

Search for files in Ubuntu, use locate package

- Install locate package:

```jsx
$sudo apt-get install locate
```

Update locate db and locate libzmq files:

```jsx
$sudo updatedb; locate libzmq
```

**To check/set the** `PKG_CONFIG_PATH` **value** 

- To view the `PKG_CONFIG_PATH` value use:

    ```
    $echo $PKG_CONFIG_PATH
    ```

- To set the `PKG_CONFIG_PATH` value use:

    ```
    $export PKG_CONFIG_PATH=/usr/lib/pkgconfig
    ```


**To Start/Stop MySQL** 

- Start MySQL in Daemon mode (restarts automatically when computer is started up)

    `$ brew services start mysql`

- Stop MySQL Daemon

    `$ brew services stop mysql`

- Once-off start MySQL (i.e. not in daemon mode)

    `$ mysql.server start`

- Stop MySQL (not in daemon mode)

    `$ mysql.server stop`


**Node.js / Express Tips** 


- Install a `node.js` project with a clean slate. This command is similar to `npm install`, except it's meant to be used in automated environments such as test platforms, continuous integration, and deployment -- or any situation where you want to make sure you're doing a clean install of your dependencies. It can be significantly faster than a regular npm install by skipping certain user-oriented features. It is also more strict than a regular install, which can help catch errors or inconsistencies caused by the incrementally-installed local environments of most npm users.

    `$ npm ci`