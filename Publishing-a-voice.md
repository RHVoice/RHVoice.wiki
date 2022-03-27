# Publishing your voice

This page is for contributors of new voices. It outlines the steps you
need to take to make your voice available to users. Links to more
detailed descriptions are also given.

## Licensing

First of all, please make it clear which license you are distributing
your voice under, so there may be no misunderstandings and bad
feelings in the future. For example, if commercial use of your voice
is not allowed, the License needs to state so unambiguously. Unless
you have a special reason not to use them, we recommend choosing one of
the [Creative Commons licenses](https://creativecommons.org/choose/).

## Windows

### Packaging

#### NVDA

When you build RHVoice on Windows, addons are created for all the
voices and saved in the build/windows/packages/nvda directory. Every
voice addon contains both the voice and language data files. But it
needs the main RHVoice addon, so let your users know that they need to
install both addons in order to use your voice.
#### SAPI

The build process on Windows also creates a SAPI5-compatible voice
installer for each voice. Find your voice installer in the
build/windows/packages/sapi/exe directory. This installer will install
everything needed for your voice to be available to any
SAPI5-compatible Windows software, such as screen readers for Windows.

Please read [this document](https://github.com/RHVoice/msi) to learn how to keep your voice
installers compatible with your future updates and voice installers
from other developers.

### Distribution

Now upload your voice addon for NVDA and voice installer for SAPI5 to
your server, or create a release in your GitHub repository, and share
the links.

There is one problem your users may come across when they
run your installer for SAPI5. The installer and the individual
components it installs are not signed, which makes some
security-related software erroneously consider them suspicious. Buying
expensive code signing certificates is not an expense an open-source
project can afford. But it means that you as a voice developer need to
explain this situation to your users.

After you publish a stable version of your voice, please help us keep
our [RHVoice.org](https://rhvoice.org) website up-to-date, so it has
links to all the latest voices available for RHVoice. Open an issue in
the [RHVoice.org repository](https://github.com/RHVoice/RHVoice.org),
sharing the link to your own webpage about your voice or, if you don't
maintain such a page, the links to the latest versions of your voice
addon for NVDA and voice installer for SAPI5.

## Android

To make your voice available in the RHVoice app for Android, please
follow the steps described [here](https://github.com/RHVoice/packages/).