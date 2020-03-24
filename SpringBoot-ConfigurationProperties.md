# SpringBoot ConfigurationProperties

```
> 功能
将配置文件自动设置到被注解的类

> @ConfigurationProperties 注解有两种使用方法
第一种，@Component + @ConfigurationProperties 。
第二种，@EnableConfigurationProperties + ConfigurationProperties 。
```

## 一  主要类

### 1 . 1 **@EnableConfigurationProperties**

```
将指定带有 @ConfigurationProperties 的类，注册成 BeanDefinition ，从而创建成 Bean 对象
> 主要特点
@Import(EnableConfigurationPropertiesImportSelector.class)
public @interface EnableConfigurationProperties {}
```



### 1 . 2 **ConfigurationPropertiesAutoConfiguration**

```Java
@Configuration
@EnableConfigurationProperties
public class ConfigurationPropertiesAutoConfiguration {

}

// 通常可以通过该方法开启
```

### 1 . 3 **EnableConfigurationPropertiesImportSelector**

```
I- ImportSelector
M- String[] selectImports(AnnotationMetadata metadata)
SC- ConfigurationPropertiesBeanRegistrar implements ImportBeanDefinitionRegistrar
```

