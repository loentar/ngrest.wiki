
## Create a new project

To create a new project open new terminal and enter:

`ngrest create Echo`

![screenshot 04](screenshots/04.png)

Project is created:

![screenshot 05](screenshots/05.png)

## Start the project

When a project is generated, an `echo` operation is added into each service. It's only provided as fast example and can be safely removed when you write your own operations.

You can start your project right after it's created:

```
cd echo
ngrest
```

Project is now built and started:

![screenshot 06](screenshots/06.png)

Now you can try your service operations: `<Ctrl>+Click` a link marked blue to open services tester in your browser.

Basic information about the service with auto-generated description:

> ![screenshot 07](screenshots/07.png)

To test `echo` operation click "echo" link:

> ![screenshot 08](screenshots/08.png)

Enter something into "text" field and click "Submit".

Result of echo operation:

> ![screenshot 09](screenshots/09.png)


## Adding new services into the project

You can add new services into existing project by using `addservice` command.

```
ngrest addservice Extra
```

