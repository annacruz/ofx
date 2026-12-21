# OFX

[![Gem Version](https://badge.fury.io/rb/ofx.svg)](https://badge.fury.io/rb/ofx)
[![Build Status](https://github.com/annacruz/ofx/actions/workflows/config.yml/badge.svg)](https://github.com/annacruz/ofx/actions)

A simple OFX (Open Financial Exchange) parser built on top of Nokogiri. Supports OFX 1.x (SGML) and 2.x (XML); see [Supported OFX versions](#supported-ofx-versions) below.

Requires Ruby 3.3 or newer.

## Disclaimer

This gem is provided "as is", without warranty of any kind, under the [MIT License](LICENSE). It parses financial statements, so validate its output before relying on it: the authors and maintainers are not liable for any loss or damage arising from its use.

## Usage

```ruby
require "ofx"

OFX("file.ofx") do
  p accounts
  p accounts.first.balance
  p accounts.first.transactions
end
```

`OFX()` accepts any of:

- a path to an existing file
- an IO object (anything that responds to `read`)
- a string with the raw OFX content

URL strings are not downloaded. Download the content yourself and pass it in:

```ruby
require "net/http"

OFX(Net::HTTP.get(URI("https://example.com/statement.ofx")))
```

Invalid files will raise an `OFX::UnsupportedFileError`.

## Supported OFX versions

OFX 1.0.0, 1.0.2, and 1.0.3 are parsed as SGML. OFX 2.0.0, 2.0.2,
2.1.1, and 2.2.0 are parsed as XML. The parser supports bank and credit-card
statements; investment statements and other OFX aggregates are not supported.

## Development

Development dependencies (RSpec, Guard, RuboCop, ...) are declared in the `Gemfile`; the gemspec only lists what the gem needs at runtime. Install the dependencies and run the test suite:

```sh
bundle install
bundle exec rspec
```

To run relevant specs automatically when files under `lib/` or `spec/` change:

```sh
bundle exec guard
```

Run the code-quality checks with:

```sh
bundle exec rubocop
```

Check the locked dependencies against the Ruby advisory database with:

```sh
bundle exec bundler-audit check --update
```

## Creator

- Nando Vieira - http://simplesideias.com.br

## Maintainer

- Anna Cruz - http://anna-cruz.com

## License

MIT, see [LICENSE](LICENSE).
