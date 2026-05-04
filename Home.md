DasBlog - The DasBlog blogging Engine reintroduced with ASP.NET Core.

One of the primary goals of this project is to preserve the essence of the original DasBlog engine while taking advantage of the modern cross platform goodness of .NET. If you are a DasBlog classic user the transition to the new DasBlog should be really straightforward.

### Our guiding principles

In developing this project we attempted to follow some [fundamental principles](https://www.poppastring.com/blog/one-hard-thing-in-software-engineering):

* Pragmatically reuse original DasBlog projects where feasible (includes reusing existing config files).
* Do not be afraid to abandon features/projects that are easily solved with a NuGet package (Pop3, CAPTCHA, Noda Time, etc.)
* Let's use Razor for "Themes"
* Port the custom logging solution to use .NET Core
* DI (Dependency Injection) all the things (avoid massive static objects)
