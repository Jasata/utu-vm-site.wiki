*JSONform, like many others similar to it, have become abandoned projects as nearly everyone are moving to comprehensive frameworks (Angular, Vue...). Such frameworks have their own place in business where great number of, functionally similar, sites are created efficiently. **However**, for a one-timer, it makes zero sense to learn a full framework just to accomplish couple of pages. The time invested will never be paid back. For needs like this project - one-off - JQuery modules and libraries are still very relevant. ...but in the case of JSONForm, it being abandoned, does not make it a very smart choice. But try as I did, I could not find a single alternative that would have come close to the requirements I had... so, here we are.*

**Requirements**
* Purely client-side solution - absolutely no server-side code, at all.
* Renders JSON into a form.
* Has drop-down selections (list of valid options).
* Can at least offer a way to write validation, if cannot validate on its own.
* Able to post to an endpoint.

## Notes

* Does not seem to have `options` to set FORM method or target. Needs to be done manually to the FORM element.
* Seems to be unable to change datatypes in `onBeforeRenderer` - or at least no way was discovered.

## Resources

* [JSONForm in GitHub](https://github.com/jsonform/jsonform) 
* [Validation in JSONForm](http://fabian-kostadinov.github.io/2014/09/22/validation-in-jsonform/)
