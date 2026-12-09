# Alert setup (about 5 min)

1. open tradingview, pick MNQ1! and set the chart to 1 min
2. at the bottom click Pine Editor, select everything in there and delete it, then paste the contents of `pdh_pdl_sweep.pine`
3. click Save (name it whatever), then Add to chart
4. click the gear next to the script name on the chart. set the trading window to 0930-1130 for NY or 1900-0000 for asia. turn ON "Format alerts for a Discord webhook"
5. in discord go to the channel you want alerts in, channel settings > Integrations > Webhooks > New Webhook > Copy Webhook URL
6. back in tradingview click Alert (top bar)
   - condition: PDH/PDL Sweep Reversal
   - pick "alert() function calls only"
   - expiration: set it as far out as it lets you
   - notifications tab: check Notify in app, check Webhook URL and paste the discord link
   - click Create
7. you'll get a heads up when a level gets swept and a LONG/SHORT message with entry, stop and targets when the setup confirms

Keep your webhook URL private: anyone with it can post to your channel.
