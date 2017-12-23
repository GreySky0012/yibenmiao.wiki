# csrf机制导致无法注册（已解决）
详细描述：第一次注册的用户cookie中没有csrf_token，导致被跨域拦截，无法注册。csrf_exempt注解无效。

解决过程：添加注解，在注解中使用setattr(request, '_dont_enforce_csrf_checks', True)屏蔽csrf检测

遗留问题：注解的格式与普通注解不同，完成参照csrf_exempt，不知道原理