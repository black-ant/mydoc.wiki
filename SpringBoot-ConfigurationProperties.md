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
	M- registerBeanDefinitions
		-> getTypes(AnnotationMetadata metadata) 方法 ,获得 @EnableConfigurationProperties 注解指定的类的数组。
		-> 逐个调用 #register(BeanDefinitionRegistry registry, ConfigurableListableBeanFactory beanFactory, Class<?> type) 方法，注册每个类对应的 BeanDefinition 对象。
	M- register
		-> 调用 #getName(Class<?> type) 方法，通过 @ConfigurationProperties 注解，获得最后要生成的 BeanDefinition 的名字
		-> 调用 #containsBeanDefinition(ConfigurableListableBeanFactory beanFactory, String name) 方法，判断是否已经有该名字的 BeanDefinition 的名字
		-> 调用 #registerBeanDefinition(BeanDefinitionRegistry registry, String name, Class<?> type) 方法，注册 BeanDefinition 
	M- getName
		-> prefix + "-" + type.getName() : type.getName()
	M- containsBeanDefinition
		-> 1 判断是否存在BeanDefination , 存在返回True
		-> 2 获取父容器 ,判断是否存在
		-> 3 均不存在 ,返回false
	M- registerBeanDefinition
    	-> 1 Assert 判断存在ConfigurationProperties注解
    	-> 2 创建 GenericBeanDefinition
    	-> 3 注册 registerBeanDefinition
    	
    	
```

### 1 . 4 **ConfigurationPropertiesBindingPostProcessorRegistrar**

```
I- ImportBeanDefinitionRegistrar 
M- registerBeanDefinitions
	-> 1 注册 registerConfigurationPropertiesBindingPostProcessor(registry);
	-> 2 注册 registerConfigurationBeanFactoryMetadata(registry);
M- registerConfigurationPropertiesBindingPostProcessor
	-> 1 创建 GenericBeanDefinition
	-> 2 setBeanClass(ConfigurationPropertiesBindingPostProcessor) + setRole
	-> 3 registry.registerBeanDefinition
M- registerConfigurationBeanFactoryMetadata
	-> 1 -> 1 创建 GenericBeanDefinition
	-> 2 setBeanClass(ConfigurationBeanFactoryMetadata) + setRole
	-> 3 registry.registerBeanDefinition
	
```

### 1 . 5 **ConfigurationBeanFactoryMetadata**

