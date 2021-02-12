```go
params := ogame.Params{
    Universe:        universe,
    Username:        username,
    Password:        password,
    Lang:            language,
    AutoLogin:       false,
    CaptchaCallback: ogame.NinjaSolver("xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"),
}
bot, _ := ogame.NewWithParams(params)
err := bot.Login()
```