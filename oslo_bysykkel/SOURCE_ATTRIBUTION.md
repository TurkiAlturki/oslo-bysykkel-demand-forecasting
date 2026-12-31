# Sources and use of external material

## GitHub project consulted

- Alvaro Gonzalez (2026), *Bike-Sharing Hourly Demand Forecasting*: https://github.com/alvarogrojas/bike-sharing-demand-forecasting
- Original repository is available under MIT, copyright (c) 2026 Alvaro Gonzalez.
- Upstream source code was **not cloned**, bundled or verbatim copied into this zip (network connectivity to GitHub from the build environment failed).
- The upstream project was consulted for its published methodological approach: temporal partitioning, cyclical calendar features, hourly regression, regression metrics and reproducible Python project structure.
- Original UCI results (e.g. RMSE 70) are not Oslo results and are not used here.
- This code was independently written for Oslo City Bike trips, with an additional PyTorch MLP, a historical-average baseline and a training-fraction comparison.

If you later copy, adapt, or merge actual code from the original repository, retain its MIT license and the original copyright notice in the redistributed copy/substantial portions. Verify any upstream changes.

Original full MIT license URL: https://github.com/alvarogrojas/bike-sharing-demand-forecasting/blob/main/LICENSE

## Dataset source

- Oslo Bysykkel, Historical Trip Data: https://oslobysykkel.no/en/open-data/historical
- License: Norwegian Licence for Open Government Data (NLOD) 2.0, https://data.norge.no/nlod/no/2.0
- `started_at` timestamps are counted after conversion to Europe/Oslo local time; uploaded October 2026 data may start on September 30 in UTC because midnight local and UTC differ.
