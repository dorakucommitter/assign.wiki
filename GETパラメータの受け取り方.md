    サンプルURL：http://localhost:8080/?val1=aaa&val2=bbb

のようなURLの場合、


    @RequestMapping(value = "/", method = RequestMethod.GET)
    public String index(
        @RequestParam String val1,
        @RequestParam String val2
    ) {
        return val1 + val2;
    }


のようなコードを書くと、val1にaaa、val2にbbbという文字列が代入されます。RequestParamで指定するパラメータ名とURLのGETパラメータ名は一致している必要があるっぽいです。