## 참고하여 개선할 사항😲

<details>
<summary><b>Batch Task</b></summary>
<div markdown="1">

- **Batch Task**
    - **Upsert**
        
        <aside>
        ☝ 다음 코드는 upsert를 설명하기 위해 가져온 코드 입니다. 
        다만 아래 코드는 없어진 data를 delete하거나 실제 수정사항이 있는 데이터만 update를 하는 로직은 구현되지 않았음을 참고하시길 바랍니다.
        
        </aside>
        
        ```python
        def daily_batch_task():
            params = {
            'page'       : 1,
            'perPage'    : get_total_count(),
            'serviceKey' : OPEN_API_SERVICE_KEY
            }
            response = requests.get(OPEN_API_URL, params=params).json()
            
            for task in response['data']:
                department, created  = Department.objects.get_or_create(name=task['진료과']) if task['진료과'] else (None, False)
                institute, created   = Institute.objects.get_or_create(name=task['연구책임기관']) if task['연구책임기관'] else (None, False)
                type, created        = Type.objects.get_or_create(name=task['연구종류']) if task['연구종류'] else (None, False)
                trial_stage, created = TrialStage.objects.get_or_create(name=task['임상시험단계(연구모형)']) if task['임상시험단계(연구모형)'] else (None, False)
                scope, created       = Scope.objects.get_or_create(name=task['연구범위']) if task['연구범위'] else (None, False)
        
                if Task.objects.filter(number=task['과제번호']).exists():
                    Task.objects.filter(number=task['과제번호']).update(
                        number           = task['과제번호'],
                        title            = task['과제명'],
                        duration         = task['연구기간'],
                        number_of_target = task['전체목표연구대상자수'],
                        department       = department,
                        institute        = institute,
                        type             = type,
                        trial_stage      = trial_stage,
                        scope            = scope
                    )
                else:
                    Task.objects.create(
                        number           = task['과제번호'],
                        title            = task['과제명'],
                        duration         = task['연구기간'],
                        number_of_target = task['전체목표연구대상자수'],
                        department       = department,
                        institute        = institute,
                        type             = type,
                        trial_stage      = trial_stage,
                        scope            = scope
                    )
        ```
        
        - `UPSERT` → `Update If Exist Or Insert` 을 사용하자.
            
            ```python
            def daily_batch_task():
                params = {
                'page'       : 1,
                'perPage'    : get_total_count(),
                'serviceKey' : OPEN_API_SERVICE_KEY
                }
                response = requests.get(OPEN_API_URL, params=params).json()
                
                for task in response['data']:
                    department, created  = Department.objects.get_or_create(name=task['진료과']) if task['진료과'] else (None, False)
                    institute, created   = Institute.objects.get_or_create(name=task['연구책임기관']) if task['연구책임기관'] else (None, False)
                    type, created        = Type.objects.get_or_create(name=task['연구종류']) if task['연구종류'] else (None, False)
                    trial_stage, created = TrialStage.objects.get_or_create(name=task['임상시험단계(연구모형)']) if task['임상시험단계(연구모형)'] else (None, False)
                    scope, created       = Scope.objects.get_or_create(name=task['연구범위']) if task['연구범위'] else (None, False)
            
            				Task.objects.update_or_create(
            					number   = task['과제번호'],
            					defaults = {
                            title            = task['과제명'],
                            duration         = task['연구기간'],
                            number_of_target = task['전체목표연구대상자수'],
                            department       = department,
                            institute        = institute,
                            type             = type,
                            trial_stage      = trial_stage,
                            scope            = scope
            					}
            				}
            ```
            
        
    - **Logging**
        - https://github.com/Wanted-Preonboarding-Backend-1st-G5/Assignment5
    - **Difference Between Two Json**
        
        ```tsx
        async updateTrialEntity(apiDatum, dbDatum) {
            const update: Partial<Trial> = {};
        
            if (apiDatum['과제명'] !== dbDatum.title)
              update['title'] = apiDatum['과제명'];
        
            if (apiDatum['진료과'] !== dbDatum.department)
              update['department'] = apiDatum['진료과'];
        
            if (apiDatum['연구책임기관'] !== dbDatum.institution)
              update['institution'] = apiDatum['연구책임기관'];
        
            if (apiDatum['전체목표연구대상자수'] !== dbDatum.subjectCount)
              update['subjectCount'] = apiDatum['전체목표연구대상자수'];
        
            if (apiDatum['연구기간'] !== dbDatum.period)
              update['period'] = apiDatum['연구기간'];
        
            if (apiDatum['연구종류'] !== dbDatum.researchType)
              update['researchType'] = apiDatum['연구종류'];
        
            if (apiDatum['임상시험단계(연구모형)'] !== dbDatum.stage)
              update['stage'] = apiDatum['임상시험단계(연구모형)'];
        
            if (apiDatum['연구범위'] !== dbDatum.scope)
              update['scope'] = apiDatum['연구범위'];
        
            return await this.trialsRepository.update({ id: dbDatum.id }, update);
          }
        ```
        
        - 비교해야 하는 필드가 많을때는 간단한 diff 로직을 구현하는게 훨씬 코드 가독성이 높아진다. 코드는 자동화를 위한게 기본이다. 자동화를 추구하자 → `개발자는 게을러야 한다`
            - 비슷한 `if` 문이 2번 이상 반복된다면 더 나은 방법이 없는지 고민해보자.
        
        ```tsx
        var diff = function(data1, data2) { 
          var difference = {}; 
          
          for(var property in data2) { 
            if(!data1.hasOwnProperty(property) || data2[property] !== data1[property]) { 
              difference[property] = data2[property]; 
            } 
          } 
          
          return difference; 
        };
        
        async updateTrialEntity(apiDatum, dbDatum) {
            return await this.trialsRepository.update({ id: dbDatum.id }, diff(apiDatum, dbDatum));
        }
        ```
        
    - **Using hash to find updated data**
        - https://github.com/Another-Glass/Assignment5_TEAM
        
        ```tsx
        // 임상정보 오브젝트마다 해쉬값을 만들어서 넣어줌
          let trials = res.data.data;
          trials.map(trial => {
            let hash = md5(JSON.stringify(trial));
            trial.hash = hash;
            return trial;
          });
        
        await createOrUpdateTrials(trials);
        ```
        
        ```tsx
        //존재유무 확인
        const alreadyTrial = await models.trial.findByPk(trial['과제번호']);
        
        if (!alreadyTrial) {
          newTrials.push(dbRawData);
        }
        
        //해쉬가 다르면 업데이트
        else if (alreadyTrial.hash !== trial.hash) {
          await models.trial.update(dbRawData, {
            where: {
              id: trial['과제번호'],
            },
          });
        }
        ```
        
        <aside>
        ☝ Hash를 사용하여 difference를 찾는것은 좋은 아이디어이다. 하지만 hash값을 생성할때 두 데이터의 포맷이 정확히 같아야 한다. Json이라면 key를 꼭 정렬해주어서 필드 순서가 동일할 수 있도록 하고 string의 포맷도 동일하게 해야한다.
        
        </aside>
        
        ```python
        In [135]: import hashlib
        In [136]: import json
        
        In [137]: iu = {"name" : "아이유", "age" : 30}
        In [138]: IU = {"age" : 30, "name" : "아이유"}
        
        In [170]: iu_json = json.dumps(iu).encode('utf-8')
        In [171]: IU_json = json.dumps(IU).encode('utf-8')
        
        In [172]: hashlib.md5(iu_json).hexdigest()
        Out[172]: 'a50a5a61076dda26f3abb131bc7bc0fd'
        
        In [173]: hashlib.md5(IU_json).hexdigest()
        Out[173]: '45154c86f5c10aa68915587c1f489509'
        
        In [174]: iu_json = json.dumps(iu, sort_keys=True).encode('utf-8')
        In [175]: IU_json = json.dumps(IU, sort_keys=True).encode('utf-8')
        
        In [178]: hashlib.md5(iu_json).hexdigest()
        Out[178]: '45154c86f5c10aa68915587c1f489509'
        
        In [179]: hashlib.md5(IU_json).hexdigest()
        Out[179]: '45154c86f5c10aa68915587c1f489509'
        ```


</div>
</details>

<details>
<summary><b>Pagination</b></summary>
<div markdown="1">

- **Pagination**
    - **Limit & Offset**
        
        ```python
        class ResearchView(View):
            def get(self, request):
                page   = int(request.GET.get('page', 1))
        
        				page_size = 20
                limit     = page_size * page
                offset    = limit - page_size
        
        				...
        				...
        
        				researches = Research.objects.select_related('range', 'institution', 'type', 'stage')\
                                        .filter(research_filter)\
                                        .order_by('-created_at')
        
                data = [{
                    'id': research.id,
                    '과제번호': research.number,
                    '과제명': research.name,
                    '연구책임기관': research.institution.name,
                    '전체목표연구대상자수': research.subject_number,
                    '연구기간': research.period,
                    '연구종류': research.type.name,
                    '임상시험단계(연구모형)': research.stage.name if research.stage else None,
                    '연구범위': research.range.name,
                    '수정날짜': research.updated_at,
                    '생성날짜': research.created_at
                } for research in researches]
        
                return JsonResponse({'data' : data[offset:limit]}, status = 200)
        ```
        
        - Limit과 offset은 input으로 그대로 받되 default 값을 정하도록 하자.
        
        ```python
        class ResearchView(View):
            def get(self, request):
                offset = int(request.GET.get('offset', 0))
                limit  = int(request.GET.get('limit', 20))
        ```
        
        - Limit과 Offset은 DB Query에 곧바로 적용해서, 꼭 필요한 데이터만 읽어오도록 하자.
        
        ```python
        				researches = Research.objects.select_related('range', 'institution', 'type', 'stage')\
                                        .filter(research_filter)\
                                        .order_by('-created_at')[offset:offset + limit]
        
                data = [{
                    'id': research.id,
                    '과제번호': research.number,
                    '과제명': research.name,
                    '연구책임기관': research.institution.name,
                    '전체목표연구대상자수': research.subject_number,
                    '연구기간': research.period,
                    '연구종류': research.type.name,
                    '임상시험단계(연구모형)': research.stage.name if research.stage else None,
                    '연구범위': research.range.name,
                    '수정날짜': research.updated_at,
                    '생성날짜': research.created_at
                } for research in researches]
        
                return JsonResponse({'data' : data}, status = 200)
        ```
        
    - **Total Count**
        - Pagination할때 count도 리턴해주자.
        
        ```python
        def get(self, request):
                try:
                    page_num = int(request.GET.get("page", 1))
                    limit    = 10
                    start    = (page_num - 1) * limit
                    end      = page_num * limit
        
                    q = Q(updated_at__gt=datetime.now() - timedelta(days=7))
        
                    clinics_unfiltered = Clinic.objects.all()
                    clinics_filtered   = Clinic.objects.filter(q).filter(is_active=True)[start:end]
        
                    if not clinics_filtered.exists():
                        return JsonResponse({"result": "NOT_MATCHING_DATA"}, status=404)
        
                    result = {
                        "data": [
                            {
                                "name"       : clinic.name,
                                "id"         : clinic.id,
                                "duration"   : clinic.duration,
                                "scope"      : clinic.scope,
                                "type"       : clinic.type,
                                "institution": clinic.institution,
                                "trial"      : clinic.trial,
                                "subjects"   : clinic.subjects,
                                "department" : clinic.department,
                                "updated_at" : clinic.updated_at.strftime("%Y-%m-%d %H:%M:%S")
                            }
                            for clinic in clinics_filtered
                        ],
                        "general_information": {
                            "count"      : clinics_filtered.count(),
                            "total_count": clinics_unfiltered.count(),
                            "page"       : page_num,
                            "total_page" : clinics_unfiltered.count() // limit + 1, 
                            "per_page"   : limit,
                        },
                    }
        
                    return JsonResponse({"result": result}, status=200)
        ```
        
        - count는 `count` aggregation 함수를 사용하자!
            - `SELECT COUNT(*) FROM table`
            - `totla_count = Clinic.objects.count()`


</div>
</details>

- Limit-Offset과 Cursor Pagination의 성능 차이점 테스트 해보기 (많은 데이터가 존재할 경우)