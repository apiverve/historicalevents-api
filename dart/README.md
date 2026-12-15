# Historical Events API - Dart/Flutter Client

Historical Events is a world history API that searches historical records by keyword to find matching events and their detailed descriptions. Paid plans add exact calendar dates and queries by year or date.

[![pub package](https://img.shields.io/pub/v/apiverve_historicalevents.svg)](https://pub.dev/packages/apiverve_historicalevents)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This is the Dart/Flutter client for the [Historical Events API](https://apiverve.com/marketplace/historicalevents?utm_source=dart&utm_medium=referral&utm_content=readme).

## Installation

Add this to your `pubspec.yaml`:

```yaml
dependencies:
  apiverve_historicalevents: ^1.2.8
```

Then run:

```bash
dart pub get
# or for Flutter
flutter pub get
```

## Usage

```dart
import 'package:apiverve_historicalevents/apiverve_historicalevents.dart';

void main() async {
  final client = HistoricaleventsClient('YOUR_API_KEY');

  try {
    final response = await client.execute({
      'text': 'moon landing'
    });

    print('Status: ${response.status}');
    print('Data: ${response.data}');
  } catch (e) {
    print('Error: $e');
  }
}
```

## Response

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

## API Reference

- **API Home:** [Historical Events API](https://apiverve.com/marketplace/historicalevents?utm_source=dart&utm_medium=referral&utm_content=readme)
- **Documentation:** [docs.apiverve.com/ref/historicalevents](https://docs.apiverve.com/ref/historicalevents?utm_source=dart&utm_medium=referral&utm_content=readme)

## Authentication

All requests require an API key. Get yours at [apiverve.com](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme).

## License

MIT License - see [LICENSE](LICENSE) for details.

---

Built with Dart for [APIVerve](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme)
