Applicable Releases: `release-0.2.0`, `release-0.3.0`

# Aim of the classes and functions

Simplify some common security related functionality.

The following is available:

* `is_valid_email` - **Function** that will test, by means of a regular expression, if a string confirms to the general accepted structure of an e-mail address. There may be some valid e-mails in the wild that will not pass as valid - just be aware of that.
* `validate_string` - **Function** to quickly validate an input string based on some common criteria for string validation.
* `mask_sensitive_string` - **Function** for easy masking of an input string
* `DataValidator` - **Base Class** not intended for direct usage. The `persistence` module classes make extensive use of the extended validator implementations.
* `StringDataValidator` - **Class** that extends `DataValidator` and provides basic string validation, similar to `validate_string()` function
* `NumberDataValidator` - **Class** that extends `DataValidator` and provides validation for numbers

# Preparing to run the example

What my help is to set the environment variable `DEBUG` to 1: `$ export DEBUG=1`. This will automatically enable debug logging as well.

# Example code

The following examples should be straight forward enough to not require any detailed analysis.

## Example usage of `is_valid_email`

```python
>>> from odc_pycommons.security import *
>>> is_valid_email('user')
False
>>> is_valid_email('user@')
False
>>> is_valid_email('user@example')
False
>>> is_valid_email('user@example.tld')
True
```

## Example usage of `validate_string`

In the following example, we start by looking at a string that passes validation. The function is used with all parameters supplied, regardless of their default values.

Following the first test, which passes, the following negative tests are demonstrated:

* String too short
* String too long
* String not starting with a letter
* String not containing at least one space
* String not initialized (`None` value)

```python
>>> from odc_pycommons.security import *
>>> validate_string(input_str='Hello World!', min_length=3, max_length=16, start_with_alpha=True, contain_at_least_one_space=True, can_be_none=False)
True
>>> validate_string(input_str='He', min_length=3, max_length=16, start_with_alpha=True, contain_at_least_one_space=True, can_be_none=False)
False
>>> validate_string(input_str='Hello amazing World!', min_length=3, max_length=16, start_with_alpha=True, contain_at_least_one_space=True, can_be_none=False)
False
>>> validate_string(input_str='5 times no', min_length=3, max_length=16, start_with_alpha=True, contain_at_least_one_space=True, can_be_none=False)
False
>>> validate_string(input_str='Hello', min_length=3, max_length=16, start_with_alpha=True, contain_at_least_one_space=True, can_be_none=False)
False
>>> validate_string(input_str=None, min_length=3, max_length=16, start_with_alpha=True, contain_at_least_one_space=True, can_be_none=False)
False
```

Parameters:

| Parameter Name | Required | Default value |
|:--------------:|:--------:|---------------|
| `input_str`                  | Yes | N/A - must be set |
| `min_length`                 | No  | 1 |
| `max_length`                 | No  | 255 |
| `start_with_alpha`           | No  | True |
| `contain_at_least_one_space` | No  | False |
| `can_be_none`                | No  | False |

## Example usage of `mask_sensitive_string`

Sometimes you may want to log sensitive information in log files, like passwords ~ what Facebook [should have done](https://threatpost.com/facebook-stored-passwords-in-plain-text-for-years/143032/)

Below is a simple example. It is based on logging the value of a `dict`, but masking sensitive field values.

```python
>>> from odc_pycommons import OculusDLogger
>>> from odc_pycommons.security import *
>>> class User:
...     def __init__(self, username: str, passphrase: str):
...             self.username = username
...             self.passphrase = passphrase
...     def __dict__(self):
...             return {'Username': self.username, 'Passphrase': mask_sensitive_string(input_str=self.passphrase)}
...
>>> LOG = OculusDLogger()
>>> neo = User('neo', 'Follow the white rabbit!')
>>> neo.username
'neo'
>>> neo.passphrase
'Follow the white rabbit!'
>>> LOG.info('User: {}'.format(neo.__dict__()))
2019-04-24 07:19:39,919 - INFO - User: {'Username': 'neo', 'Passphrase': '********'}
>>>
```

Parameters:

| Parameter Name | Required | Default value |
|:--------------:|:--------:|---------------|
| `input_str`             | Yes | N/A - must be set |
| `mask_flag`             | No | `DEPRECATED` will be removed in a future release |
| `use_fixed_mask_length` | No | True |
| `mask_length`           | No | 8    |
| `mask_char`             | No | "*"  |
| `logger_impl`           | No | Default `OculusDLogger` instance |

## Example usage of  `DataValidator`

Base class used by `StringDataValidator` and `NumberDataValidator`.

The base class can be initialized with a logger using the parameter `logger` (default is to use the default logger that logs to `STDOUT`).

There is only one class method you can use to override with your own implementation should you wish to. The source code comments should be sufficient for an overview of how to accomplish this.

## Example usage of `StringDataValidator`

Example usage:

```python
>>> from odc_pycommons.security import *
>>> string_validator = StringDataValidator()
>>> string_validator.validate('Hello World!')
True
>>> string_validator.validate('Hello World!', min_length=3, max_length=5)
False
```

Parameters for the `StringDataValidator.`**`validate`** method:

| Parameter Name | Required | Default value |
|:--------------:|:--------:|---------------|
| `data`                       | Yes | N/A - must be set |
| `min_length`                 | No  | 1 |
| `max_length`                 | No  | 255 |
| `start_with_alpha`           | No  | True |
| `contain_at_least_one_space` | No  | False |
| `can_be_none`                | No  | False |

## Example usage of `NumberDataValidator`

Todo...