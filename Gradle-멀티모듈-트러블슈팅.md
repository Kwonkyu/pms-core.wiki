# Gradle 하위모듈의 이름이 중복되는 경우 Task 간 순환참조 발생

https://github.com/gradle/kotlin-dsl-samples/issues/999#issuecomment-412457195

https://github.com/gradle/gradle/issues/847

알려진 이슈긴 한데 의도된 건지 딱히 수정될 것 같지는 않다. 모듈은 디렉토리가 아니기 때문에 모듈명을 다시 생각해보는게 좋을지도.
```kotlin
include(":application:domain:product")
findProject(":application:domain:product")?.name = "product-domain"
include(":application:service:product")
findProject(":application:service:product")?.name = "product-service"
```
급한대로 이런 식으로 모듈 별 이름을 다르게 지정해서 대체할 수 있음.