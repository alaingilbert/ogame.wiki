```go
params := ogame.Params{
    Universe:        universe,
    Username:        username,
    Password:        password,
    Lang:            language,
    AutoLogin:       false,
    CaptchaCallback: func(question, icons []byte) (int64, error) {
        body := &bytes.Buffer{}
        writer := multipart.NewWriter(body)
        part, _ := writer.CreateFormFile("question", "question.png")
        _, _ = io.Copy(part, bytes.NewReader(question))
        part1, _ := writer.CreateFormFile("icons", "icons.png")
        _, _ = io.Copy(part1, bytes.NewReader(icons))
        _ = writer.Close()

        req, _ := http.NewRequest(http.MethodPost, "https://www.ogame.ninja/api/v1/captcha/solve", body)
        req.Header.Add("Content-Type", writer.FormDataContentType())
        req.Header.Set("NJA_LIC_UUID", "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx")
        resp, _ := http.DefaultClient.Do(req)
        defer resp.Body.Close()
        if resp.StatusCode != 200 {
            return 0, errors.New("failed to auto solve captcha")
        }
        by, _ := ioutil.ReadAll(resp.Body)
        var answerJson struct {
            Answer int64 `json:"answer"`
        }
        _ = json.Unmarshal(by, &answerJson)
        return answerJson.Answer, nil
    },
}
bot, _ := ogame.NewWithParams(params)
err := bot.Login()
```