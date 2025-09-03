
# Celery Basic

1. 도커실행
```
docker compose up -d
```

2. celery 실행
window 사용시
```
celery -A tasks worker -l info -P solo
```
```
celery -A tasks worker -l info
```


3. 일반 실행 테스트
```
python -i tasks.py

process(2, 3)
```

4. 백그라운드 실행 테스트
```
python -i tasks.py

process.delay(2, 3)

```

5. 결과 값 핸들링
```
python -i tasks.py
result = process.delay(3, 4)
result.get()
```

6. id 값으로 조회
```
python -i tasks.py
result = process.delay(5, 4)

# 다른 cli 열고
python -i tasks.py
result = process.AsyncResult("id")
result.ready()
result.status
result.get()
```