# Getting Started with Fix

Fix is a testing framework that separates specifications from test execution. This guide will help you start using Fix in your Ruby projects.

## Installation

```ruby
# In your Gemfile
gem "fix", ">= 1.0.0.beta10"
```

Then run:
```sh
bundle install
```

## Your First Test

```ruby
# test.rb
require "fix"

# Write a specification
Fix :HelloWorld do
  it MUST eq "Hello, World!"
end

# Test an implementation
Fix[:HelloWorld].test { "Hello, World!" }
```

Run it:
```sh
ruby test.rb
```

## Core Concepts

### Specifications

Fix uses requirement levels to define expectations:
```ruby
Fix :Number do
  it MUST eq 42        # Required
  it SHOULD be_even    # Recommended
  it MAY be_positive   # Optional
end
```

### Method Chaining

Test methods using the `on` keyword:
```ruby
Fix :Calculator do
  on(:new, 2) do        # Calculator.new(2)
    on(:add, 3) do      # .add(3)
      it MUST be 5      # Assert result
    end
  end
end

Fix[:Calculator].test { Calculator }
```

## Next Steps

- Learn about [Testing Semantics](Testing-Semantics) to understand Fix's design philosophy
- See [available matchers](https://rubydoc.info/github/fixrb/fix/) for writing specifications
- Check the [examples directory](https://github.com/fixrb/fix/tree/main/examples) for more use cases

## See Also

- [Full Documentation](https://rubydoc.info/github/fixrb/fix/)
- [Writing Specifications](Writing-Specifications)
- [Test Execution](Test-Execution)