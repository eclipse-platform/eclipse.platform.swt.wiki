# Getting started

If you are new to or want to learn SWT-GTK development, please see the
[comprehensive SWT-GTK development
guide](Devel-GTK-Dev-guide "wikilink")

# SWT-GTK development articles

  - [Comprehensive SWT development
    guide](Devel-GTK-Dev-guide "wikilink")

## GTK compilation

  - [Compiling various versions of
    GTK](Devel-GTK-Compiling-Gtk "wikilink")
  - [JHBuild : Compile newest GTK+ versions and it's dependencies with
    with jhbuild](Devel-GTK-jhbuild "wikilink")
  - [Defining a version specific GTK macro to prevent compilation
    errors](Devel-GTK-Version-specific-macro "wikilink")
  - [Using locally compiled GTK libraries with native GTK
    snippets](Devel-GTK-pkg‐config-compiled-GTK "wikilink")

## SWT JNI compilation and os_custom development

  - [Eliminating "sentinel" warnings on SWT JNI
    compilation](Devel-GTK-Sentinel-warning "wikilink")
  - [os_custom development (SwtFixed
    implementation)](Devel-GTK-os_custom "wikilink")

## GTK CSS

  - [Avoid "expected valid selector" warnings in console
    output](Devel-GTK-CSS-selector "wikilink")

## Debugging

  - [Getting more information from a jvm
    crash](Devel-GTK-crashstack "wikilink")

## Accessibility

  - [ATK Introduction](https://wiki.eclipse.org/SWT/Devel/Gtk/Atk "wikilink")

## Equinox launcher

  - For GTK related Equinox launcher information, refer to the [Equinox
    documentation](Misc-Equinox-GTK "wikilink").

## Coding

  - [Prototyping GTK snippets via Program Interface (PI)
    Snippets](Devel-GTK-PI "wikilink")

## Testing

  - [SWT JUnit tests](Devel-GTK-JUnitTests "wikilink")
  - [Platform UI/JFace tests for SWT
    developers](Devel-GTK-platformTests "wikilink")

## Uploading your patch

  - [Patch submission
    guidelines](Devel-GTK-Patch-guidelines "wikilink")

## Miscellaneous

  - [Finding which version of GTK your Eclipse runs
    on](Devel-GTK-GtkVersion "wikilink")
  - [Enabling icons in menus, buttons, and more in
    GNOME3](Devel-GTK-GNOME-icons "wikilink")
  - [Determining what version of GTK shipped with
    Fedora](Devel-GTK-GtkPackageFedora "wikilink")
  - [GNOME documentation on changes from GTK2 to
    GTK3](https://developer-old.gnome.org/gtk3/stable/gtk-migrating-2-to-3.html)
  - [How to fix massive import errors after repository
    reset](SWT-Errors-after-repository-reset "wikilink")
  - [Fix "missing gtk-\*.so" file errors when launching a child
    Eclipse](Devel-GTK-Missing-so-file-errors "wikilink")

# Wayland specific development articles

Wayland
[(wiki)](https://en.wikipedia.org/wiki/Wayland_\(display_server_protocol\))
is a rendering engine, intended to be a replacement for X Window System
[(wiki)](https://en.wikipedia.org/wiki/X_Window_System).

## Launching Wayland

In Fedora 21+, you can run things on Wayland. There are several ways:

## Log into GNOME Wayland

Log out and then on the logon screen, click on the gear icon and select
"Gnome Wayland". [See example
screenshot](http://fedoramagazine.org/wp-content/uploads/2014/10/gdm-wayland.png).
As of 4.8 Eclipse is very usable on Wayland full time, barring a few
smaller issues.

## Launch Gnome Wayland in other Virtual Console

Alternatively, you can press Ctl+Alt+F3 etc.. to launch a [virtual
console](https://en.wikipedia.org/wiki/Virtual_Console). You login with
your own user. Then run Gnome Wayland via:

`   gnome-session --session gnome-wayland`

## Kill unresponsive Wayland session

You may find sometimes that Wayland with GNOME becomes unresponsive. In
this case, switch back to your original virtual terminal (using Ctlr +
Alt + F\[1,2,3,4...\]).

Running the following command will give you the PID of the process that
needs to be killed in order to end the GNOME Wayland session:

```
  ps aux | grep `<TTY_NUMBER>` | grep "gnome-session --session gnome-wayland" | grep -v dbus | awk '{print $2}'                # where `<TTY_NUMBER>` is the tty Wayland is running on (i.e. tty[1,2,3,4...])
```

You can then kill it using:

```
 sudo kill PID               # where PID is the PID of process found from the step above
```

To make this a bit easier I have written a script that does this all in
one step.

```
 export PID="$(ps aux | grep $1 | grep "gnome-session --session gnome-wayland" | grep -v dbus | awk '{print $2}')"
 kill $PID
```

Simply run the script using:

```
 kill_gnome_wayland `<TTY_NUMBER>`            # where `<TTY_NUMBER>` is the tty Wayland is running on (i.e. tty[1,2,3,4...])
```

Note: to kill the process you may/may not need to use sudo.

## How to identify if your app runs on Wayland as backend

Wayland has a notion of XWayland. This is so that you can run GTK2 apps
on Wayland. Since Wayland and X applications look almost the same, it's
tricky to tell them apart.

There are several ways to tell.

  - Launch Gtk Inspector. Under "General" tab, look under "GDK Backend".
  - Launch looking glass "lg", top left click on "Windows" Tab, then
    click on one of the applications in the list, inspect 'Gtype'. E.g

```
           Gtype:MetaWindowX11          # X11
           Gtype:MetaWindowWayland      # Wayland
```

# Useful Eclipse wiki pages

These are pages mostly for special interest.

  - Useful tools/shortcuts within Eclipse to make SWT development easier
    [Useful Eclipse
    Shortcuts](Devel-GTK-Useful-Eclipse-shortcuts "wikilink")

# Further reading beyond this wiki

  - SWT tagged posts on Leo's blog:
    [CoffeeOrientedProgramming.com](https://coffeeorientedprogramming.com/category/programming/swt/)
  - How to update Fedora Eclipse to from stable to rawhide [Eclipse to
    Rawhide](https://coffeeorientedprogramming.wordpress.com/2015/07/27/how-to-update-eclipse-to-bleeding-edge-rawhide/)
  - Introduction to bash scripting [Bash for Beginners
    Guide](http://tldp.org/LDP/Bash-Beginners-Guide/html/index.html)
