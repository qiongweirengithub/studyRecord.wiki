# 门面模式:
 
# 核心类与方法解读:
  ## LoggerFactory:
  ###   private static String STATIC_LOGGER_BINDER_PATH = "org/slf4j/impl/StaticLoggerBinder.class";
        使用classloader加载上述class, 所有实现了Log4j接口的包名称都是上述的.

