# 微信小程序
## 小程序登录 
   1. 授权的操作
## 小程序请求
##  小程序二维码的生成
1. [获取二维码文档](https://developers.weixin.qq.com/miniprogram/dev/api/getWXACodeUnlimit.html)
2. 后台java实现

    @ResponseBody
    @RequestMapping(value = "/wechar/qecode", method = RequestMethod.GET)
    public void wecharqr(HttpServletResponse responsex,
                         @RequestParam(name="page", required = false,defaultValue = "pages/start/start") String page,
                         @RequestParam(name="scene", required = false,defaultValue = "1") String scene) throws IOException {

        //请求参数
        String params = "appid=" + wxappid + "&secret=" + wxsecret  + "&grant_type=client_credential" ;
        //发送请求
        String sr = HttpUtil.sendGet("https://api.weixin.qq.com/cgi-bin/token", params);
        log.info("微信返回：{}",sr);
        if(StringUtilities.isEmpty(sr)){
            log.info("微信返回为空");
        }
        JSONObject json = JSONObject.fromObject(sr);
        //用户的唯一标识（openid）
        String access_token = (String) json.get("access_token");
        //获取会话密钥（session_key）
        int expires_in =(Integer) json.get("expires_in");
         stringRedisTemplate.opsForValue().set("channel_access_token",access_token,expires_in-100);
        String redis_access_token=access_token;

        Map paramsc = new HashMap();
        paramsc.put("scene", scene);  //参数
        paramsc.put("page", page); //位置
        paramsc.put("width", 430);
        byte[] re= HttpUtil.doImgPost("https://api.weixin.qq.com/wxa/getwxacodeunlimit?access_token="+redis_access_token,paramsc);
        HttpHeaders headers = new HttpHeaders();
        responsex.setContentType("image/jpeg");
        OutputStream stream;
        stream = responsex.getOutputStream();
        stream.write(re);
        stream.flush();
        stream.close();
    }

