# csrf机制导致无法注册
详细描述：第一次注册的用户cookie中没有csrf_token，导致被跨域拦截，无法注册。csrf_exempt注解无效。