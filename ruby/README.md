# Historical Events API - Ruby Gem

Historical Events is a world history API that searches historical records by keyword to find matching events and their detailed descriptions. Paid plans add exact calendar dates and queries by year or date.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'apiverve_historicalevents'
```

And then execute:

```bash
$ bundle install
```

Or install it yourself as:

```bash
$ gem install apiverve_historicalevents
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```ruby
require 'apiverve_historicalevents'

# Initialize the client
client = APIVerve::Historicalevents::Client.new(api_key: "YOUR_API_KEY")

# Make a request
response = client.execute({ text: "moon landing" })

# Print the response
puts response
```


### Error Handling

```ruby
begin
  response = client.execute({ text: "moon landing" })
  puts response["data"]
rescue APIVerve::Historicalevents::ValidationError => e
  puts "Validation error: #{e.errors.join(', ')}"
rescue APIVerve::Historicalevents::APIError => e
  puts "API error: #{e.message}"
  puts "Status code: #{e.status_code}"
end
```

### Debug Mode

```ruby
# Enable debug logging
client = APIVerve::Historicalevents::Client.new(
  api_key: "YOUR_API_KEY",
  debug: true
)
```

## Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "count": 7,
    "totalCount": 7,
    "filteredOn": [
      "text"
    ],
    "events": [
      {
        "year": "1969",
        "month": "05",
        "day": "18",
        "date": "1969/05/18",
        "event": "Apollo program: Apollo 10 (Tom Stafford, Gene Cernan, John Young) is launched, on the full dress-rehearsal for the Moon landing.",
        "range": "May",
        "granularity": "year",
        "datePrecision": "day"
      },
      {
        "year": "1969",
        "month": "05",
        "day": null,
        "date": "1969/05",
        "event": "Apollo program: Apollo 10 returns to Earth, after a successful 8-day test of all the components needed for the upcoming first manned Moon landing.",
        "range": "May",
        "granularity": "year",
        "datePrecision": "month"
      },
      {
        "year": "1969",
        "month": "07",
        "day": null,
        "date": "1969/07",
        "event": "The Apollo 11 astronauts return from the first successful Moon landing, and are placed in biological isolation for several days, on the chance they may have brought back lunar germs. The airless lunar environment is later determined to preclude microscopic life.",
        "range": "July",
        "granularity": "year",
        "datePrecision": "month"
      },
      {
        "year": "1971",
        "month": "02",
        "day": null,
        "date": "1971/02",
        "event": "Apollo program: Apollo 14 returns to Earth after the third manned Moon landing.",
        "range": "February",
        "granularity": "year",
        "datePrecision": "month"
      },
      {
        "year": "1973",
        "month": "01",
        "day": null,
        "date": "1973/01",
        "event": "Elvis Presley's concert in Hawaii. The first worldwide telecast by an entertainer watched by more people than watched the Apollo moon landings.",
        "range": "January",
        "granularity": "year",
        "datePrecision": "month"
      },
      {
        "year": "2019",
        "month": "07",
        "day": "20",
        "date": "2019/07/20",
        "event": "Soyuz MS-13 is launched to the International Space Station on the 50th anniversary of the Apollo 11 moon landing.",
        "range": "July",
        "granularity": "day",
        "datePrecision": "day"
      },
      {
        "year": "2023",
        "month": "08",
        "day": "23",
        "date": "2023/08/23",
        "event": "Chandrayaan-3 mission initiates first Moon landing in Indian history.",
        "range": "August",
        "granularity": "day",
        "datePrecision": "day"
      }
    ]
  }
}
```

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/historicalevents?utm_source=rubygems&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/historicalevents?utm_source=ruby&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/historicalevents?utm_source=ruby&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This gem is available under the [MIT License](LICENSE).
