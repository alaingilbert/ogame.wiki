```go
ninjaApiKey := "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
params := ogame.Params{
    Universe:        universe,
    Username:        username,
    Password:        password,
    Lang:            language,
    AutoLogin:       false,
    CaptchaCallback: ogame.NinjaSolver(ninjaApiKey),
}
bot, _ := ogame.NewWithParams(params)
err := bot.Login()
```