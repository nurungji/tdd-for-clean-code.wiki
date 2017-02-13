# 첫 Django 애플리케이션과 첫 단위 테스트
Django는 여러분의 코드를 앱 형태로 구조화하도록 도와줍니다.

작업 목록 앱을 시작해볼까요.
1) 먼저 virtualenv를 활성화합니다. 
> cd ../Script/
> . activate

2)
```shell
$python manage.py startapp lists
``` 
```
suprelists         < 여기서 실행합니다.
       └ db.sqlite3
       └ functional_tests.py
       └ lists
          └ admin.py
          └ __init__.py
          └ migrations
                   └ __init__.py
          └ models.py            
..........[생략]..........
```
superlists/superlists와 같은 위치에 superlists/lists라는 폴더가 생성
lists는 모델, 뷰 등의 템플릿을 가지고 있다.
우리의 관심사인 test 템플릿도 존재

#단위 테스트는 무엇이고, 기능 테스트와 어떤 차이가 있을까?
```
※ 기능 테스트
 - 사용자 관점에서 애플리케이션 외부를 테스트
 - 상위 테스트
 - 제대로 된 기능성을 갖춘 애플리케이션 구축
```
```
※ 단위 테스트
 - 프로그래머 관점에서 내부를 테스트
 - 하위 테스트
 - 깔끔하고 버그 없는 코드 작성
```
(본 개발 과정에서는 양쪽 테스트 모두 적용)

###**테스트를 적용한 작업 순서★★**
1. 기능 테스트를 작성해서 사용자 관점의 새로운 기능성을 정의
2. 기능 테스트 실패 후, 어떻게 코드를 작성해야 테스트를 통과할지 생각
3. 단위 테스트 실패 -> 단위 테스트 통과할 정도의 최소한의 코드만 작성
(기능 테스트가 완전해질 때까지 과정 2~3을 반복)
4. 기능 테스트를 재실행하여 통과 여부 확인
(4번 과정에서 새로운 단위 테스트를 작성해야 할 수 있음)

#Django에서의 단위 테스트
###홈페이지 뷰를 위한 단위 테스트 작성
list/test.py
```python
from django.test import TestCase
# Create your tests here.
```
- Django는 특수한 TestCase 버전을 사용
- unittest.TestCase의 확장 버전

고의적인 실패 테스트를 만들어 보자!
list/tests.py
```python
from django.test import TestCase

class SmokeTest(TestCase):
    
    def test_bad_maths(self):
        self.assertEqual(1 + 1, 3)
```
테스트를 실행하자! manage.py 명령을 이용한다.
```shell
$ python manage.py test
```
2!=3이 False라고 에러를 발생

#Django의 MVC, URL, 뷰 함수
- Django는 모델-뷰-컨트롤러(MVC) 패턴을 따른다.
- 뷰는 컨트롤러와 비슷한 역할을 수행
- 뷰는 보이는 부분을 담당하는 템플릿이라는 개념으로 사용

### Django의 주요 역할은 사용자가 특정 URL을 요청했을 때 어떤 처리를 할지 결정 

###Django의 처리 흐름
1. 특정 URL에 대한 HTTP "요청"을 받는다.
2. Django는 특정 규칙을 이용해서 해당 요청에 어떤 뷰함수를 실행할지 결정한다.
3. 이 뷰 기능이 요청을 처리해서 HTTP "응답"으로 반환한다.

따라서 우리가 테스트해야 할 것은 두가지다.
- URL의 사이트 루트("/")를 해석해서 특정 뷰 기능에 매칭시킬 수 있는가?
- 이 뷰 기능이 특정 HTML을 반환하게 해서 기능 테스트를 통과할 수 있는가?

테스트 코드부터 수정해봅니다.
lists/tests.py 
```python
from django.core.urlresolvers import resolve
from django.test import TestCase
from lists.views import home_page #1

class HomePageTest(TestCase):
    def test_root_url_resolves_to_home_page_view(self):
        found = resolve('/') #2
        self.assertEqual(found.func, home_page)
```
[2,3] resolve는 django가 내부적으로 사용하는 함수로, URL을 해석해서 일치하는 뷰 함수를 찾는다.
여기서는 "/"(사이트 루트)가 호출될 때 resolve를 실행해서 home_page라는 함수를 호출한다.
[1] home_page는 어떤 함수일까? 
    * 곧 작성하게 될 뷰 함수
    * HTML을 반환
    * lists/views.py에 저장

위에서 작성한 테스트 실행
```shell
$ python manage.py test
```
ImportError: cannot import name 'home_page'
이제 실패한 기능 테스트와 단위 테스트를 이용하여 코드 작성해봅시다.

#마침내 실질적인 애플리케이션 코드를 작성한다.
- 아직은 배우는 단계이므로 한 번에 한 줄의 코드만 수정
- 실패 테스트를 해결하기 위한 최소한의 수정

lists/views.py
```python
from django.shortcuts import render

# Create your views here.
home_page = None
```
##Go test!!
```
Destroying test database for alias 'default'...
E
======================================================================
ERROR: test_root_url_resolves_to_home_page_view (lists.tests.HomePageTest)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\_Dev\tdd-for-clean-code-python\superlists\lists\tests.py", line 7, in test_root_url_resolves_to_home_page_view
    found = resolve('/') #2
  File "D:\_Dev\venv-34\lib\site-packages\django\core\urlresolvers.py", line 489, in resolve
    return get_resolver(urlconf).resolve(path)
  File "D:\_Dev\venv-34\lib\site-packages\django\core\urlresolvers.py", line 353, in resolve
    raise Resolver404({'tried': tried, 'path': new_path})
django.core.urlresolvers.Resolver404: {'tried': [[<RegexURLResolver <RegexURLPattern list> (admin:admin) ^admin/>]], 'path': ''}

----------------------------------------------------------------------
Ran 1 test in 0.026s

FAILED (errors=1)

Process finished with exit code 1
```
#urls.py
- urls.py라는 파일을 이용해서 어떻게 URL을 뷰 함수에 맵필할지 정의
- superlists/superlists폴더에 전체 사이트를 대상으로 하는 메인 urls.py가 존재

superlists/urls.py
```python
from django.conf.urls import patterns, include, url
from django.contrib import admin

urlpatterns = patterns('',
    # Examples:
    # url(r'^$', 'superlists.views.home', name='home'),
    # url(r'^blog/', include('blog.urls')),

    url(r'^admin/', include(admin.site.urls)),
)
```
- 다른 파일들과 마찬가지로 도움이 되는 주석과 사용 방법이 존재
- url항목은 정규표현으로 시작
- 어떤 URL을 해석해서 어떤 함수로 요청을 보낼지 정의
- 대상 함수는 superlists.views.home처럼 마침표 조합의 형태
- include를 이용해서 다른 urls.py 파일을 지정도 가능

지금은 기본으로 관리 사이트를 위한 하나의 url항목이 존재하는데 사용하지 않으므로 주석처리
superlists/urls.py
```python
from django.conf.urls import patterns, include, url
from django.contrib import admin

urlpatterns = patterns('',
    # Examples:
    # url(r'^$', 'superlists.views.home', name='home'),
    # url(r'^blog/', include('blog.urls')),

    # url(r'^admin/', include(admin.site.urls)),
)
```

superlists/urls.py
```python
from django.conf.urls import patterns, include, url
from django.contrib import admin

urlpatterns = patterns('',
    # Examples:
    url(r'^$', 'superlists.views.home', name='home'),
    # url(r'^blog/', include('blog.urls')),

    # url(r'^admin/', include(admin.site.urls)),
)
```
```
D:\_Dev\venv-34\Scripts\python.exe D:/_Dev/tdd-for-clean-code-python/superlists/manage.py test
Creating test database for alias 'default'...
Destroying test database for alias 'default'...
E
======================================================================
ERROR: test_root_url_resolves_to_home_page_view (lists.tests.HomePageTest)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\_Dev\venv-34\lib\site-packages\django\core\urlresolvers.py", line 97, in get_callable
    mod = import_module(mod_name)
  File "D:\_Dev\venv-34\lib\importlib\__init__.py", line 109, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
  File "<frozen importlib._bootstrap>", line 2254, in _gcd_import
  File "<frozen importlib._bootstrap>", line 2237, in _find_and_load
  File "<frozen importlib._bootstrap>", line 2224, in _find_and_load_unlocked
ImportError: No module named 'superlists.views'
[...생략...]
django.core.exceptions.ViewDoesNotExist: Could not import superlists.views.home. Parent module superlists.views does not exist.
```
일단 404에러는 발생하지 않습니다.
그러나 superlists.views.home이 찾지 못하는 에러 발생
앞의 lists의 home_page객체를 가리키도록 변경

superlists/urls.py
```python
from django.conf.urls import patterns, include, url
from django.contrib import admin

urlpatterns = patterns('',
    # Examples:
    url(r'^$', 'lists.views.home_page', name='home'),    
)
```
##Go test again!
Traceback
```
django.core.exceptions.ViewDoesNotExist: Could not import lists.views.home_page. View is not callable.
```
단위 테스트가 URL과 lists/view.py에 있는 home_page = None 사이의 링크를 만들었다.
하지만 home_page가 아직 함수가 아니기 때문에 호출할 수 없다.
None을 실제 함수로 변경
##모든 코드 변경은 테스트에 의해 검증돼야 한다.

lists/views.py
```python
from django.shortcuts import render

# Create your views here.
def home_page():
    pass
```

##Test until die!!!
```
Creating test database for alias 'default'...
Destroying test database for alias 'default'...
.
----------------------------------------------------------------------
Ran 1 test in 0.005s

OK
```
###Yeeeesssss!!
#뷰를 위한 단위 테스트
뷰를 위한 테스트 작성 -> 단순한 빈 함수X, HTML 형식의 실제 응답을 반환하는 함수를 작성
lists/tests.py
```python
from django.core.urlresolvers import resolve
from django.test import TestCase
from django.http import HttpRequest

from lists.views import home_page

class HomePageTest(TestCase):

    def test_root_url_resolves_to_home_page_view(self):
        found = resolve('/')
        self.assertEqual(found.func, home_page)

    def test_home_page_returns_correct_html(self):
        request = HttpRequest() #1
        response = home_page(request) #2
        self.assertTrue(response.content.startswith(b'<html>')) #3
        self.assertIn(b'<title>To-Do lists</title>', response.content) #4
        self.assertTrue(response.content.endswith(b'</html>')) #5
```
[1] HttpRequest객체를 생성 -> 사용자가 어떤 요청을 브라우저에 보내는지 확인
[2] home_page뷰에 전달해서 응답을 취득
   객체는 HttpResponse라는 클래스의 인스턴스
[3, 5]
[4]

##단위 테스트는 기능 테스트에 의해 파생되며 더 실제 코드에 가깝다. 
##Go test!!
```
TypeError: home_page() takes 0 positional arguments but 1 was given
```

##단위 테스트-코드 주기
1. 터미널에서 단위 테스트를 실행해서 어떻게 실패하는지 확인한다.
2. 편집기상에서 현재 실패 테스트를 수정하기 위한 최소한의 코드를 변경한다.
**[반복]**

- 코드 품질을 높이고 싶다면 코드 변경을 최소화
- 최소환한 코드는 하나하나 테스트에 의해 검증 필수
- 고된 작업이라 생각될 수 있지만 한번 익숙해지기 시작하면 속도는 빨라진다.
- 아무리 자신 있는 부분이라도 작은 단위로 나누어 코드를 변경하자!!!

## Let's do it!!:+1: 
###최소한의 코드 변경
lists/views.py
```python
def home_page(request):
    pass
```
###테스트
```
self.assertTrue(response.content.startwith(b'<html>'))
AttributeError: 'NoneType' object has no attribute 'content'
```
###코드: 가정한 대로 django.http.httpResponse를 사용한다.
lists/views.py
```python
from django.http import HttpResponse

# Create your views here.
def home_page(request):
    return HttpResponse()
```
### 다시 테스트
```
self.assertTrue(response.content.startswith(b'<html>'))
AssertionError: b'<title>To-Do lists</title>' not found in b'<html>'
```
### 다시 코드
lists/views.py
```python
def home_page(request):
    return HttpResponse('<html><title>To-Do lists</title>')
```
### 테스트
```
AssertionError: b'<title>To-Do lists</title>' not found in b'<html>'
```
### 코드
lists/views.py
```python
def home_page(request):
    return HttpResponse('<html><title>To-Do lists</title></html>')
```
### 테스트: 거의 다 왔다
```
self.assertTrue(response.content.endswith(b'</html>'))
AssertionError: False is not true
```
### 드디어 마지막!
lists/views.py
```python
def home_page(request):
    return HttpResponse('<html><title>To-Do lists</title></html>')
```
### 확실한가?
```shell
$ python manage.py test
```
```
Creating test database for alias 'default'...
..
----------------------------------------------------------------------
Ran 2 tests in 0.004s

OK
Destroying test database for alias 'default'...
```

##이젠 기능테스트를 해봅시다!!
```
$ python functional_tests.py
```
```
F
======================================================================
FAIL: test_can_start_a_list_and_retrieve_it_later (__main__.NewVisitorTest)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:/_Dev/tdd-for-clean-code-python/superlists/funtional_tests.py", line 22, in test_can_start_a_list_and_retrieve_it_later
    self.fail('Finish the test!')
AssertionError: Finish the test!

----------------------------------------------------------------------
Ran 1 test in 5.890s

FAILED (failures=1)
```
여기서 실패는 작업 완료 메시지를 출력하기 위해 심어둔 AssertionError때문이다.
#그렇습니다. 성공입니다!!!
##드디어 우리의 웹페이지가 만들어졌습니다.

#CH3 정리
- Django 앱 실행
- Django 단위 테스트 실행자
- 기능 테스트와 단위 테스트의 차이
- Django URL 해석 및 urls.py
- Django 뷰 함수 및 요청, 응답 객체
- 기본 HTML 반환