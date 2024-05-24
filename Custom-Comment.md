#  Class 공통 주석 <br>
<br>

*  File -> Settings -> Editor -> Live Template <br>
  왼쪽 상단 + 를 클릭 후 Template Group 선택 <br> <br>
  ![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/b95a28c9-3716-4d6e-bfb1-5fc77aa94836)
<br>
<br>

* Create New Group 창에 **custom template** 으로 입력 후 OK

![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/a8b301b5-1f94-4670-96a7-c04ccf93fdaf)


* 생성한 템플릿(custom template) 을 선택한 뒤 상단의 + 를 클릭 후 1. Live Template 선택

![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/e6260be4-db33-4143-a5bd-1924e64888b0) <br>
![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/6fa28833-2818-4360-bea6-930add4ac241)


<br>



* 다음과 같이 정보를 입력한다 <br> <br>
**Abbreviation**: aClass <br>
**Description**: class custom template <br>
**Template text**: <br>

```
/*
 * <pre>
 * 
 * </pre>
 * @author      : $user$
 * @date        : $date$
*/
```

![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/ffab53dd-4b0f-4d6d-a687-44021f518727)

<br>

* **Edit Varialbes** 클릭 (변수 처리 항목 설정) <br>
![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/4de15007-08ae-4b65-978f-2dbd5243da31)

<br>

* 각 Name 변수에 다음과 같은 Expression을 선택한 후 Skip if defined 에 체크한다.
![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/deb04239-e756-47a7-aef0-55eb08385fa3)


* 하단의 **Define** 을 클릭 한다.

![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/d462dd1d-ae3a-4c65-b690-0a6dc652eb78)

* 다음과 같이 체크한다.


![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/8a619029-1e3e-40b5-818c-1c472a9951d6)



# Method 공통 주석
<br> 

Method 공통 주석도 동일한 방법으로 실행 한다.
* custom template 선택 후 상단의 + 버튼 클릭
<br>

![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/6fa28833-2818-4360-bea6-930add4ac241)

<br>

* 다음과 같이 정보를 입력한다.

<br>

**Abbreviation** : aMethod
<br>
**Description** : method custom template
<br>
**Template text** : 
```
/* 
 * <pre>
 *
 * </pre>
 *
 * @author      : $user$
 * @date        : $date$
 * @param       : $param$
 * @return      : $return$
 * @throws      : 
*/
```
![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/cd94b822-f6e2-4a03-9662-1a2e32c839d2)

<br>

* **Edit Varialbes** 클릭 (변수 처리 항목 설정) <br>
* 각 변수들을 설정 해주고 Skip if defined 체크
<br>

![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/9d95aa44-8011-403b-94a3-2309a3030256)

* **Define** 을 클릭 후 다음과 같이 체크

![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/8a619029-1e3e-40b5-818c-1c472a9951d6)


# 주석 사용하기
* 사용하려는 위치 (클래스 상단 / 메소드 상단)에 커서를 두고 ctrl + J 를 누르고 <br>
템플릿을 선택해서 사용한다.

![image](https://github.com/coincorezo/core-pjt-be/assets/106756457/cbdc5869-1f50-4f2a-8dad-91371afdc9e5)


