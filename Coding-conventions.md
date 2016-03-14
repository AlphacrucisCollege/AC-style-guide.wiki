Adopting common coding standards allows someone looking at new code for the first time to quickly get to the _intent_ of the code, rather than waste time figuring out the _syntax_.


# Python

## Syntax

* PEP8 is your friend
    - **Line lengths**: 79 is good for reading side-by-side diffs and for writing on phones/tablets, _but don't limit your
      lines to 79 if it means your code looks significantly uglier or is harder to read_. Django in particular makes
      79 difficult, since the combination of indented code and calling a model's methods (i.e.
      `MyModel.objects.get_or_create(field_1=abc, field_2=123)` can leave you with very little available space.

## Python versions, and common packages

Unless there is a compelling reason not to…

* __Python__ >= 3.4
* __Testing__ pytest
* __Virtualenvs__ use them, or use Docker (for your own sanity, really)


# PHP
