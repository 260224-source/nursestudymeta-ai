conceptKey: 'D_TERM1',
          category: '개념 정의',
          text: `[개념 정의] 추출된 핵심 개념인 '${term1}'의 정확한 정의와 구조적·생리적 특징을 교재를 보지 않고 설명할 수 있다.`,
          reverse: false
        },
        {
          id: 'q2',
          conceptKey: 'D_COMPARE',
          category: '개념 대조',
          text: `[개념 대조] '${term2}'와(과) '${term3}'의 차이점 및 상호작용 관계를 백지에 비교표로 정리해 설명할 수 있다.`,
          reverse: false
        },
        {
          id: 'q3',
          conceptKey: 'D_FLOW',
          category: '기전 흐름',
          text: `[기전 흐름] "${flowSnippet}"으로 이어지는 원인과 결과의 인과 순서를 중간 단계 생략 없이 설명할 수 있다.`,
          reverse: false
        },
        {
          id: 'q4',
          conceptKey: 'D_CLINICAL',
          category: '임상 적용',
          text: `[임상 적용] 이 교재의 생리·병태생리 기전이 실제 환자의 임상 증상 사정이나 간호중재 근거로 어떻게 연결되는지 설명할 수 있다.`,
          reverse: false
        },
        {
          id: 'q5',
          conceptKey: 'D_ILLUSION',
          category: '익숙함 착각 점검',
          text: `[익숙함 착각 점검 - 역채점] 방금 입력한 교재 본문의 용어들이 눈에 익숙하게 읽히므로, 별도의 백지 인출 테스트 없이도 시험에서 헷갈리지 않을 것 같다.`,
          reverse: true
        }
      ];

      // 본문 문장 기반 동적 문항 생성
      const sentences = cleanText
        .split(/[.?!]\s+|\n+/)
        .map((s) => s.replace(/^\[.+?\]\s*/, '').trim())
        .filter((s) => s.length >= 18);

      const s1 = sentences[0] || `${term1}은(는) 인체의 항상성 유지와 정상 기능 수행에 핵심적인 역할을 담당한다.`;
      const s2 = sentences[1] || `${term2}의 변화는 ${term3}의 활성화를 유도하여 연쇄적인 생리 반응을 일으킨다.`;
      const s3 = flowSentences[0] || `${term1} 자극 → ${term2} 활성화 → ${term3} 반응 유발의 순서로 기전이 진행된다.`;

      const makeDynamicQuestions = (tierLabel) => [
        {
          id: 'DQ1',
          linkedConceptKey: 'D_TERM1',
          linkedConceptLabel: `${term1}의 핵심 정의 및 원리`,
          question: `[${tierLabel}] 입력된 교재 내용에 근거할 때, '${term1}'에 대한 설명으로 가장 타당한 것은?`,
          options: [
            `교재 핵심 원리: ${s1.slice(0, 85)}${s1.length > 85 ? '...' : ''}`,
            `'${term1}'은(는) 모든 생리적 기전과 무관하게 독립적으로 억제되는 비활성 물질이다.`,
            `'${term1}'의 작용은 오직 외부 환경 자극이 완전히 차단될 때만 일시적으로 나타난다.`,
            `'${term1}'은(는) 항상성 조절과 반대 방향으로 작용하여 세포 기능을 정지시킨다.`
          ],
          correctIndex: 0,
          causalChain: `${term1} 인식 → 구조·기능적 특성 파악 → 정상 생리 기전 유지`,
          trapNote: `교재 첫머리에 제시된 '${term1}'의 본질적 정의를 정확히 인출하지 못하면 유사 용어 선택지에서 혼동하기 쉽습니다.`
        },
        {
          id: 'DQ2',
          linkedConceptKey: 'D_FLOW',
          linkedConceptLabel: '교재 핵심 기전 및 인과 흐름',
          question: `[${tierLabel}] 본문에서 설명하는 생리적·병태생리적 인과 흐름의 연결로 가장 정확한 것은?`,
          options: [
            `결과 반응이 먼저 일어난 뒤 초기 자극이 역방향으로 생성된다.`,
            `핵심 인과 경로: ${s3.slice(0, 88)}${s3.length > 88 ? '...' : ''}`,
            `${term2}와(과) ${term3}은 서로 완전히 차단되어 어떠한 신호도 주고받지 않는다.`,
            `기전의 중간 조절 단계가 생략되어 자극 즉시 최종 반응이 종료된다.`
          ],
          correctIndex: 1,
          causalChain: s3,
          trapNote: '화살표(->)나 인과 접속어로 연결된 앞뒤 순서를 뒤바꾸어 기억하는 것이 가장 흔한 메타인지 착각입니다.'
        },
        {
          id: 'DQ3',
          linkedConceptKey: 'D_COMPARE',
          linkedConceptLabel: `${term2}와 ${term3}의 상호작용`,
          question: `[${tierLabel}] 교재에 제시된 '${term2}' 및 '${term3}'의 기전적 연관성을 바르게 해석한 것은?`,
          options: [
            `연관 기전: ${s2.slice(0, 85)}${s2.length > 85 ? '...' : ''}`,
            `두 요소는 동일한 구조물이므로 기능적 차이나 조절 기전이 존재하지 않는다.`,
            `${term2}이(가) 활성화되면 ${term3}의 기능은 영구적으로 소실된다.`,
            `임상적 사정 시 두 지표 모두 정상 범위를 벗어나도 생리적 영향이 없다.`
          ],
          correctIndex: 0,
          causalChain: `${term2} 변화 → 조절 매개체 작용 → ${term3}의 기능적 반응 유도`,
          trapNote: '비교되는 두 개념의 공통점과 차이점을 표 형태로 대조해 백지에 적어보는 연습이 필요합니다.'
        },
        {
          id: 'DQ4',
          linkedConceptKey: 'D_CLINICAL',
          linkedConceptLabel: '기전 이상 시 임상 추론 및 간호 적용',
          question: `[${tierLabel}] 만약 본문에 기술된 '${term1}'에서 '${term2}'로 이어지는 정상 기전에 장애가 발생했을 때, 간호사가 우선적으로 추론해야 할 방향은?`,
          options: [
            '정상 기전이 차단되었으므로 후속 보상 반응과 이상 징후 발생 여부를 집중 사정한다.',
            '기전 장애는 일시적 현상이므로 활력징후나 증상 변화를 관찰할 필요가 없다.',
            '정상 생리 기전을 더욱 강하게 억제하는 중재를 즉시 시행한다.',
            '원인 기전과 무관한 부위의 단순 대증 요법만 반복한다.'
          ],
          correctIndex: 0,
          causalChain: `${term1}·${term2} 기전 장애 → 보상 기전 가동 또는 병태생리적 증상 발현 → 표적 사정 및 간호중재 적용`,
          trapNote: '단순 암기를 넘어 "이 기전이 고장 나면 환자에게 어떤 증상이 나타날까?"를 역추론하는 것이 고메타인지 학습법입니다.'
        }
      ];

      return {
        id: 'custom',
        title: topicTitle,
        conceptTags,
        surveyItems,
        quizzes: {
          low: {
            label: '저메타인지 / 익숙함 착각 위험군 — 맞춤형 핵심 용어·인과 인출형',
            questions: makeDynamicQuestions('기초 인출')
          },
          mid: {
            label: '중메타인지 / 개념 연결 부족군 — 맞춤형 기전 연결·비교형',
            questions: makeDynamicQuestions('기전 연결')
          },
          high: {
            label: '고메타인지 / 임상 추론 준비군 — 맞춤형 병태생리 추론형',
            questions: makeDynamicQuestions('임상 추론')
          }
        },
        retest: [
          {
            id: 'DR1',
            question: `[검증 1] 방금 학습한 '${term1}'의 핵심 기전 흐름으로 가장 정확한 것은?`,
            options: [
              '원인 자극 없이 최종 결과만 단독으로 발생한다.',
              s3.slice(0, 90) + (s3.length > 90 ? '...' : ''),
              `${term2}이(가) 모든 생리적 반응을 영구 정지시킨다.`,
              '기전의 인과 순서는 매번 무작위로 바뀐다.'
            ],
            correctIndex: 1,
            explanation: `교재의 핵심 인과 흐름인 "${s3}"의 순서를 정확히 인출할 수 있어야 합니다.`
          },
          {
            id: 'DR2',
            question: `[검증 2] '${term2}'와(과) '${term3}'의 기전 이상을 사정할 때 가장 올바른 메타인지적 학습 태도는?`,
            options: [
              '교재를 눈으로 여러 번 읽으며 형광펜만 칠한다.',
              '교재를 덮고 백지에 인과 화살표(→)를 그리며 각 단계의 이유를 소리 내어 설명해 본다.',
              '용어의 첫 글자만 외우고 기전 연결은 생략한다.',
              '확신이 없어도 정답을 맞혔다면 완벽히 아는 것으로 간주한다.'
            ],
            correctIndex: 1,
            explanation: '익숙함의 착각(Fluency Illusion)을 벗어나려면 백지 인출(Retrieval Practice)을 통해 인과 고리를 직접 재구성해야 합니다.'
          }
        ]
      };
    }

    // =========================================================================
    // 4. 전역 애플리케이션 상태 (State)
    // =========================================================================
    const state = {
      currentStage: 1,
      activeSampleKey: 'muscle', // 'muscle' | 'hf' | 'custom'
      currentModule: PRESET_MODULES.muscle,
      surveyAnswers: {}, // { q1: 1~5, ... }
      preConfidence: 80,
      assignedTier: 'low', // 'low' | 'mid' | 'high'
      quizAnswers: {}, // { [qId]: { selectedOption: number, confidence: 'sure'|'unsure'|'guess' } }
      quizResults: null, // 채점 결과 객체
      postConfidence: 85,
      retestAnswers: {}, // { [rId]: { selectedOption: number, confidence: 'sure'|'unsure'|'guess' } }
      reflectionIllusion: '',
      retrievalRatio: 60
    };

    // =========================================================================
    // 5. DOM 요소 캐싱 & 유틸리티
    // =========================================================================
    const els = {
      headerTopicBadge: document.getElementById('header-topic-badge'),
      btnDemoFill: document.getElementById('btn-demo-fill'),
      btnResetAll: document.getElementById('btn-reset-all'),
      stepNavBtns: document.querySelectorAll('.step-nav-btn'),
      toastBanner: document.getElementById('toast-banner'),
      toastMessage: document.getElementById('toast-message'),

      // Stage 1
      stage1: document.getElementById('stage-1'),
      btnSampleMuscle: document.getElementById('btn-sample-muscle'),
      btnSampleHf: document.getElementById('btn-sample-hf'),
      textbookInput: document.getElementById('textbook-input'),
      textbookCharCount: document.getElementById('textbook-char-count'),
      btnAnalyzeTextbook: document.getElementById('btn-analyze-textbook'),
      analysisModeBadge: document.getElementById('analysis-mode-badge'),
      extractedConceptTags: document.getElementById('extracted-concept-tags'),
      surveyQuestionsContainer: document.getElementById('survey-questions-container'),
      preConfidenceSlider: document.getElementById('pre-confidence-slider'),
      preConfidenceDisplay: document.getElementById('pre-confidence-display'),
      stage1ValidationMsg: document.getElementById('stage1-validation-msg'),
      btnSubmitStage1: document.getElementById('btn-submit-stage1'),
      stage1ResultCard: document.getElementById('stage1-result-card'),
      diagTierTitle: document.getElementById('diag-tier-title'),
      diagScoreBadge: document.getElementById('diag-score-badge'),
      diagPredictedVal: document.getElementById('diag-predicted-val'),
      diagDescription: document.getElementById('diag-description'),
      diagPrescription: document.getElementById('diag-prescription'),
      diagSubscores: document.getElementById('diag-subscores'),
      overrideTierSelect: document.getElementById('override-tier-select'),
      btnGoStage2: document.getElementById('btn-go-stage2'),

      // Stage 2
      stage2: document.getElementById('stage-2'),
      stage2TierBadge: document.getElementById('stage2-tier-badge'),
      stage2QuizTitle: document.getElementById('stage2-quiz-title'),
      stage2PrePred: document.getElementById('stage2-pre-pred'),
      quizQuestionsContainer: document.getElementById('quiz-questions-container'),
      stage2ValidationMsg: document.getElementById('stage2-validation-msg'),
      btnSubmitStage2: document.getElementById('btn-submit-stage2'),
      stage2FeedbackSection: document.getElementById('stage2-feedback-section'),
      calibrationStatusPill: document.getElementById('calibration-status-pill'),
      calPreScore: document.getElementById('cal-pre-score'),
      calActualScore: document.getElementById('cal-actual-score'),
      calCorrectCount: document.getElementById('cal-correct-count'),
      calGapCard: document.getElementById('cal-gap-card'),
      calGapValue: document.getElementById('cal-gap-value'),
      calGapDesc: document.getElementById('cal-gap-desc'),
      quadIllusionCount: document.getElementById('quad-illusion-count'),
      quadMismatchCount: document.getElementById('quad-mismatch-count'),
      quadLuckyCount: document.getElementById('quad-lucky-count'),
      quadMasteredCount: document.getElementById('quad-mastered-count'),
      calAiCoachMsg: document.getElementById('cal-ai-coach-msg'),
      errorNotesContainer: document.getElementById('error-notes-container'),
      btnGoStage3: document.getElementById('btn-go-stage3'),

      // Stage 3
      stage3: document.getElementById('stage-3'),
      postConfidenceSlider: document.getElementById('post-confidence-slider'),
      postConfidenceDisplay: document.getElementById('post-confidence-display'),
      retestQuestionsContainer: document.getElementById('retest-questions-container'),
      reflectionIllusion: document.getElementById('reflection-illusion'),
      reflectionRatioSlider: document.getElementById('reflection-ratio-slider'),
      ratioReadLabel: document.getElementById('ratio-read-label'),
      ratioRetrievalLabel: document.getElementById('ratio-retrieval-label'),
      stage3ValidationMsg: document.getElementById('stage3-validation-msg'),
      btnSubmitStage3: document.getElementById('btn-submit-stage3'),
      stage3FinalDashboard: document.getElementById('stage3-final-dashboard'),
      finalImprovementBadge: document.getElementById('final-improvement-badge'),
      beforeGapPill: document.getElementById('before-gap-pill'),
      barBeforePredTxt: document.getElementById('bar-before-pred-txt'),
      barBeforePred: document.getElementById('bar-before-pred'),
      barBeforeActTxt: document.getElementById('bar-before-act-txt'),
      barBeforeAct: document.getElementById('bar-before-act'),
      afterGapPill: document.getElementById('after-gap-pill'),
      barAfterPredTxt: document.getElementById('bar-after-pred-txt'),
      barAfterPred: document.getElementById('bar-after-pred'),
      barAfterActTxt: document.getElementById('bar-after-act'),
      barAfterAct: document.getElementById('bar-after-act'),
      btnCopyReport: document.getElementById('btn-copy-report')
    };

    let toastTimer = null;
    function showToast(msg) {
      els.toastMessage.textContent = msg;
      els.toastBanner.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        els.toastBanner.classList.add('hidden');
      }, 3200);
    }

    function updateStepperUI() {
      els.stepNavBtns.forEach((btn) => {
        const step = Number(btn.dataset.stepNav);
        const badge = btn.querySelector('.step-badge');
        btn.classList.remove(
          'border-teal-600', 'bg-teal-50/70', 'text-teal-950', 'shadow-sm',
          'border-slate-200', 'bg-white', 'text-slate-600', 'hover:bg-slate-50',
          'border-emerald-300', 'bg-emerald-50/40', 'text-emerald-900'
        );
        badge.classList.remove('bg-teal-600', 'text-white', 'bg-slate-200', 'text-slate-600', 'bg-emerald-600');

        if (step === state.currentStage) {
          btn.classList.add('border-teal-600', 'bg-teal-50/70', 'text-teal-950', 'shadow-sm');
          badge.classList.add('bg-teal-600', 'text-white');
        } else if (step < state.currentStage) {
          btn.classList.add('border-emerald-300', 'bg-emerald-50/40', 'text-emerald-900');
          badge.classList.add('bg-emerald-600', 'text-white');
        } else {
          btn.classList.add('border-slate-200', 'bg-white', 'text-slate-600', 'hover:bg-slate-50');
          badge.classList.add('bg-slate-200', 'text-slate-600');
        }
      });

      els.stage1.classList.toggle('hidden', state.currentStage !== 1);
      els.stage2.classList.toggle('hidden', state.currentStage !== 2);
      els.stage3.classList.toggle('hidden', state.currentStage !== 3);
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // =========================================================================
    // 6. STAGE 1: 교재 로드, 태그 & 설문 렌더링, 사전 진단 계산
    // =========================================================================
    function updateSampleButtonStyles() {
      const isMuscle = state.activeSampleKey === 'muscle';
      const isHf = state.activeSampleKey === 'hf';

      els.btnSampleMuscle.className = isMuscle
        ? 'px-3 py-2 rounded-xl text-xs font-bold border transition bg-teal-600 text-white border-teal-600 shadow-sm'
        : 'px-3 py-2 rounded-xl text-xs font-bold border transition bg-white text-slate-700 border-slate-300 hover:bg-slate-50';

      els.btnSampleHf.className = isHf
        ? 'px-3 py-2 rounded-xl text-xs font-bold border transition bg-teal-600 text-white border-teal-600 shadow-sm'
        : 'px-3 py-2 rounded-xl text-xs font-bold border transition bg-white text-slate-700 border-slate-300 hover:bg-slate-50';
    }

    function renderStage1Content() {
      const mod = state.currentModule;
      els.headerTopicBadge.textContent = `현재 교재: ${mod.title}`;
      updateSampleButtonStyles();

      // 핵심 개념 태그 렌더링
      els.extractedConceptTags.innerHTML = mod.conceptTags
        .map(
          (item) => `
          <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-bold bg-white text-slate-800 border border-slate-200 shadow-xs">
            <span class="px-1.5 py-0.5 rounded text-[10px] font-extrabold bg-teal-50 text-teal-700">${item.type}</span>
            <span>${item.tag}</span>
          </span>
        `
        )
        .join('');

      // 5개 리커트 문항 렌더링
      const likertLabels = [
        { val: 1, text: '전혀 그렇지 않다' },
        { val: 2, text: '그렇지 않다' },
        { val: 3, text: '보통이다' },
        { val: 4, text: '그렇다' },
        { val: 5, text: '매우 그렇다' }
      ];

      els.surveyQuestionsContainer.innerHTML = mod.surveyItems
        .map((item, idx) => {
          const selectedVal = state.surveyAnswers[item.id];
          return `
            <div class="p-4 sm:p-5 rounded-xl border ${selectedVal ? 'border-teal-300 bg-teal-50/20' : 'border-slate-200 bg-white'} transition">
              <div class="flex items-start gap-2.5">
                <span class="w-6 h-6 rounded-lg bg-slate-800 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">${idx + 1}</span>
                <div class="flex-1">
                  <p class="text-xs sm:text-sm font-bold text-slate-800 leading-relaxed">${item.text}</p>
                  <div class="mt-3.5 grid grid-cols-5 gap-1.5 sm:gap-2.5">
                    ${likertLabels
                      .map((opt) => {
                        const checked = selectedVal === opt.val;
                        return `
                          <label class="cursor-pointer select-none">
                            <input type="radio" name="survey_${item.id}" value="${opt.val}" class="sr-only survey-radio" data-qid="${item.id}" ${checked ? 'checked' : ''} />
                            <div class="p-2 rounded-lg border text-center transition ${
                              checked
                                ? 'border-teal-600 bg-teal-600 text-white font-bold shadow-xs'
                                : 'border-slate-200 bg-slate-50 text-slate-600 hover:bg-slate-100'
                            }">
                              <div class="text-xs sm:text-sm font-extrabold">${opt.val}점</div>
                              <div class="text-[10px] sm:text-[11px] mt-0.5 leading-tight">${opt.text}</div>
                            </div>
                          </label>
                        `;
                      })
                      .join('')}
                  </div>
                </div>
              </div>
            </div>
          `;
        })
        .join('');

      document.querySelectorAll('.survey-radio').forEach((radio) => {
        radio.addEventListener('change', (e) => {
          const qid = e.target.dataset.qid;
          state.surveyAnswers[qid] = Number(e.target.value);
          els.stage1ValidationMsg.classList.add('hidden');
          renderStage1Content();
        });
      });
    }

    function loadSampleTextbook(sampleKey) {
      const sample = SAMPLE_TEXTBOOKS[sampleKey];
      state.activeSampleKey = sampleKey;
      state.currentModule = PRESET_MODULES[sampleKey];
      state.surveyAnswers = {};
      state.quizAnswers = {};
      state.quizResults = null;
      state.retestAnswers = {};
      els.textbookInput.value = sample.content;
      els.textbookCharCount.textContent = `${sample.content.length}자 입력됨`;
      els.stage1ResultCard.classList.add('hidden');
      els.stage2FeedbackSection.classList.add('hidden');
      els.stage3FinalDashboard.classList.add('hidden');
      els.analysisModeBadge.textContent = `AI 개념 및 기전 흐름 추출 완료 (${sample.title})`;
      renderStage1Content();
    }

    function evaluateStage1Diagnosis() {
      const mod = state.currentModule;
      const allAnswered = mod.surveyItems.every((item) => Boolean(state.surveyAnswers[item.id]));
      if (!allAnswered) {
        els.stage1ValidationMsg.classList.remove('hidden');
        showToast('5개의 개념 맞춤형 진단 문항에 모두 응답해 주세요.');
        return;
      }

      let totalScore = 0;
      const subscoreList = [];

      mod.surveyItems.forEach((item) => {
        const raw = state.surveyAnswers[item.id];
        const scored = item.reverse ? 6 - raw : raw;
        totalScore += scored;
        subscoreList.push({
          category: item.category,
          scored,
          raw,
          reverse: item.reverse
        });
      });

      // 총점(5~25점)에 따른 메타인지 수준 분류
      let tier = 'mid';
      if (totalScore <= 13) {
        tier = 'low';
      } else if (totalScore <= 19) {
        tier = 'mid';
      } else {
        tier = 'high';
      }

      state.assignedTier = tier;
      renderStage1DiagnosisCard(totalScore, subscoreList);
      els.stage1ResultCard.classList.remove('hidden');
      els.stage1ResultCard.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      showToast('사전 메타인지 진단 분석이 완료되었습니다!');
    }

    function renderStage1DiagnosisCard(totalScore, subscoreList) {
      const tier = state.assignedTier;
      const meta = {
        low: {
          title: '저메타인지 · 익숙함 착각(Fluency Illusion) 위험군',
          badgeClass: 'bg-rose-100 text-rose-800',
          desc: `메타인지 점검 총점은 ${totalScore}/25점인 반면, 사전 예상 정답률은 ${state.preConfidence}%로 설정하셨습니다. 교재를 눈으로 읽었을 때의 익숙함을 실제 인출 능력으로 착각할 위험이 높은 상태입니다.`,
          prescription: '핵심 전공 용어의 정확한 정의와 1단계 인과 순서(A → B → C)를 백지에 직접 인출하는 기초 구조화 퀴즈 4문항이 배정되었습니다.'
        },
        mid: {
          title: '중메타인지 · 개념 간 인과 연결 보완군',
          badgeClass: 'bg-amber-100 text-amber-800',
          desc: `메타인지 점검 총점은 ${totalScore}/25점입니다. 개별 개념은 어느 정도 파악하고 있으나, 복합 기전의 순서나 대조 개념 간의 차이를 정밀하게 연결하는 연습이 필요합니다.`,
          prescription: '기전 단계의 선후 관계와 대조 개념 비교 적용력을 검증하는 중급 인출 퀴즈 4문항이 배정되었습니다.'
        },
        high: {
          title: '고메타인지 · 임상 사례 및 병태생리 추론 준비군',
          badgeClass: 'bg-emerald-100 text-emerald-800',
          desc: `메타인지 점검 총점은 ${totalScore}/25점으로, 자신의 이해 수준을 객관적으로 점검하고 있습니다. 단순 암기를 넘어 임상 환자 사례에 기전을 적용해 보는 고차원 인출 훈련이 적합합니다.`,
          prescription: '질환 병태생리와 간호중재 근거를 통합 추론하는 고난도 임상 사례 퀴즈 4문항이 배정되었습니다.'
        }
      }[tier];

      els.diagTierTitle.textContent = meta.title;
      els.diagScoreBadge.textContent = `총점 ${totalScore} / 25점`;
      els.diagScoreBadge.className = `px-3 py-1 rounded-full text-sm font-bold ${meta.badgeClass}`;
      els.diagPredictedVal.textContent = `${state.preConfidence}%`;
      els.diagDescription.textContent = meta.desc;
      els.diagPrescription.textContent = meta.prescription;
      els.overrideTierSelect.value = tier;

      els.diagSubscores.innerHTML = subscoreList
        .map(
          (s) => `
          <li class="flex items-center justify-between py-1 border-b border-slate-200/70 last:border-none">
            <span class="font-medium text-slate-600">${s.category}${s.reverse ? ' (역채점)' : ''}</span>
            <span class="font-extrabold ${s.scored <= 2 ? 'text-rose-600' : s.scored === 3 ? 'text-amber-600' : 'text-teal-700'}">${s.scored} / 5점</span>
          </li>
        `
        )
        .join('');
    }

    // =========================================================================
    // 7. STAGE 2: 수준별 퀴즈 렌더링 & 확신도 기반 AI 오답 노트
    // =========================================================================
    function renderStage2Quiz() {
      const mod = state.currentModule;
      const quizSet = mod.quizzes[state.assignedTier];

      els.stage2TierBadge.textContent = quizSet.label;
      els.stage2QuizTitle.textContent = `[${mod.title}] 수준별 인출 퀴즈 & 정답 확신도 체크`;
      els.stage2PrePred.textContent = `${state.preConfidence}%`;
      els.stage2ValidationMsg.classList.add('hidden');

      const confOptions = [
        { key: 'sure', label: '100% 확신 (설명 가능)', color: 'peer-checked:bg-teal-600 peer-checked:text-white peer-checked:border-teal-600' },
        { key: 'unsure', label: '50% 애매함 (긴가민가)', color: 'peer-checked:bg-amber-500 peer-checked:text-white peer-checked:border-amber-500' },
        { key: 'guess', label: '0% 찍음 (모름)', color: 'peer-checked:bg-rose-600 peer-checked:text-white peer-checked:border-rose-600' }
      ];

      els.quizQuestionsContainer.innerHTML = quizSet.questions
        .map((q, idx) => {
          const ans = state.quizAnswers[q.id] || {};
          return `
            <article class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
              <div class="flex items-center justify-between gap-2 flex-wrap mb-2.5">
                <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-xs font-extrabold bg-slate-900 text-white">
                  Q${idx + 1}. 인출 문항
                </span>
                <span class="text-xs font-semibold text-indigo-700 bg-indigo-50 px-2.5 py-1 rounded-md border border-indigo-100">
                  연계 개념: ${q.linkedConceptLabel}
                </span>
              </div>

              <h3 class="text-sm sm:text-base font-bold text-slate-900 leading-relaxed">${q.question}</h3>

              <!-- 4지선다 보기 -->
              <div class="mt-4 space-y-2">
                ${q.options
                  .map((optText, optIdx) => {
                    const isSelected = ans.selectedOption === optIdx;
                    return `
                      <label class="flex items-start gap-3 p-3.5 rounded-xl border cursor-pointer transition ${
                        isSelected
                          ? 'border-teal-600 bg-teal-50/70 text-teal-950 font-semibold'
                          : 'border-slate-200 bg-slate-50/40 hover:bg-slate-100/70 text-slate-700'
                      }">
                        <input type="radio" name="quiz_opt_${q.id}" value="${optIdx}" class="mt-0.5 accent-teal-600 quiz-opt-radio" data-qid="${q.id}" ${isSelected ? 'checked' : ''} />
                        <span class="text-xs sm:text-sm leading-relaxed"><strong class="mr-1.5">${optIdx + 1})</strong>${optText}</span>
                      </label>
                    `;
                  })
                  .join('')}
              </div>

              <!-- 나의 정답 확신도 선택 -->
              <div class="mt-4 pt-4 border-t border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
                <span class="text-xs font-extrabold text-slate-700">📌 나의 정답 확신도 (필수):</span>
                <div class="grid grid-cols-3 gap-2">
                  ${confOptions
                    .map((c) => {
                      const isChecked = ans.confidence === c.key;
                      return `
                        <label class="cursor-pointer">
                          <input type="radio" name="quiz_conf_${q.id}" value="${c.key}" class="sr-only peer quiz-conf-radio" data-qid="${q.id}" ${isChecked ? 'checked' : ''} />
                          <div class="px-2.5 py-1.5 rounded-lg border border-slate-200 bg-white text-slate-600 text-[11px] sm:text-xs font-bold text-center transition ${c.color}">
                            ${c.label}
                          </div>
                        </label>
                      `;
                    })
                    .join('')}
                </div>
              </div>
            </article>
          `;
        })
        .join('');

      document.querySelectorAll('.quiz-opt-radio').forEach((r) => {
        r.addEventListener('change', (e) => {
          const qid = e.target.dataset.qid;
          state.quizAnswers[qid] = {
            ...(state.quizAnswers[qid] || {}),
            selectedOption: Number(e.target.value)
          };
          els.stage2ValidationMsg.classList.add('hidden');
          renderStage2Quiz();
        });
      });

      document.querySelectorAll('.quiz-conf-radio').forEach((r) => {
        r.addEventListener('change', (e) => {
          const qid = e.target.dataset.qid;
          state.quizAnswers[qid] = {
            ...(state.quizAnswers[qid] || {}),
            confidence: e.target.value
          };
          els.stage2ValidationMsg.classList.add('hidden');
          renderStage2Quiz();
        });
      });
    }

    function gradeStage2Quiz() {
      const mod = state.currentModule;
      const questions = mod.quizzes[state.assignedTier].questions;

      const allComplete = questions.every((q) => {
        const a = state.quizAnswers[q.id];
        return a && typeof a.selectedOption === 'number' && Boolean(a.confidence);
      });

      if (!allComplete) {
        els.stage2ValidationMsg.classList.remove('hidden');
        showToast('4문항 모두 정답과 확신도를 선택해 주세요.');
        return;
      }

      // 1단계 개념별 자기평가 점수 매핑
      const stage1ScoreMap = {};
      mod.surveyItems.forEach((s) => {
        const raw = state.surveyAnswers[s.id] || 3;
        stage1ScoreMap[s.conceptKey] = s.reverse ? 6 - raw : raw;
      });

      let correctCount = 0;
      let illusionCount = 0; // 100% 확신 + 오답
      let mismatchCount = 0; // 1단계 고평가(4~5점) + 오답
      let luckyCount = 0; // 확신 낮음 + 정답
      let masteredCount = 0; // 100% 확신 + 정답

      const itemDetails = questions.map((q, idx) => {
        const ans = state.quizAnswers[q.id];
        const isCorrect = ans.selectedOption === q.correctIndex;
        const stage1ConceptScore = stage1ScoreMap[q.linkedConceptKey] || 3;
        const isCrossMismatch = !isCorrect && stage1ConceptScore >= 4;

        if (isCorrect) correctCount++;
        if (isCrossMismatch) mismatchCount++;

        let quadrantType = '';
        let badgeLabel = '';
        let badgeClass = '';
        let cardBorder = '';
        let diagnosisText = '';

        if (!isCorrect && ans.confidence === 'sure') {
          illusionCount++;
          quadrantType = 'illusion';
          badgeLabel = '🚨 위험 착각 (100% 확신 + 오답)';
          badgeClass = 'bg-rose-100 text-rose-800 border-rose-300';
          cardBorder = 'border-rose-400 bg-rose-50/20';
          diagnosisText = '가장 위험한 메타인지 사각지대입니다! 개념이 눈에 익어 완전히 안다고 확신했지만, 핵심 인과 조건을 반대로 기억하고 있었습니다.';
        } else if (!isCorrect) {
          quadrantType = 'unmastered';
          badgeLabel = '⚠️ 인출 실패 (확신 부족 + 오답)';
          badgeClass = 'bg-amber-100 text-amber-800 border-amber-300';
          cardBorder = 'border-amber-300 bg-amber-50/15';
          diagnosisText = '스스로도 긴가민가했던 구간이 실제 오답으로 이어졌습니다. 아래 기전 화살표 흐름을 백지에 2회 반복 인출하세요.';
        } else if (isCorrect && ans.confidence !== 'sure') {
          luckyCount++;
          quadrantType = 'lucky';
          badgeLabel = '🎲 요행 정답 (확신 부족 + 정답)';
          badgeClass = 'bg-indigo-100 text-indigo-800 border-indigo-300';
          cardBorder = 'border-indigo-300 bg-indigo-50/15';
          diagnosisText = '정답은 맞혔지만 확신이 없었으므로 실전 시험에서 보기가 바뀌면 틀릴 가능성이 높습니다. 기전 근거를 확실히 고정하세요.';
        } else {
          masteredCount++;
          quadrantType = 'mastered';
          badgeLabel = '✅ 메타인지 일치 (100% 확신 + 정답)';
          badgeClass = 'bg-emerald-100 text-emerald-800 border-emerald-300';
          cardBorder = 'border-emerald-300 bg-emerald-50/15';
          diagnosisText = '자신의 이해도를 정확히 예측했고 실제 인출에도 성공한 완전 습득 개념입니다.';
        }

        return {
          idx,
          question: q,
          ans,
          isCorrect,
          stage1ConceptScore,
          isCrossMismatch,
          quadrantType,
          badgeLabel,
          badgeClass,
          cardBorder,
          diagnosisText
        };
      });

      const actualPercent = Math.round((correctCount / questions.length) * 100);
      const gap = actualPercent - state.preConfidence; // 음수면 과대평가

      state.quizResults = {
        correctCount,
        total: questions.length,
        actualPercent,
        gap,
        illusionCount,
        mismatchCount,
        luckyCount,
        masteredCount,
        itemDetails
      };

      renderStage2Feedback();
      els.stage2FeedbackSection.classList.remove('hidden');
      els.stage2FeedbackSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
      showToast('AI 메타인지 오답 노트가 생성되었습니다!');
    }

    function renderStage2Feedback() {
      const r = state.quizResults;
      els.calPreScore.textContent = `${state.preConfidence}%`;
      els.calActualScore.textContent = `${r.actualPercent}%`;
      els.calCorrectCount.textContent = `${r.total}문항 중 ${r.correctCount}문항 정답`;

      const gapSign = r.gap > 0 ? `+${r.gap}%p` : `${r.gap}%p`;
      els.calGapValue.textContent = gapSign;

      if (r.gap <= -20) {
        els.calibrationStatusPill.textContent = '🚨 과대평가 착각 (Overconfidence) 경고';
        els.calibrationStatusPill.className = 'px-4 py-2 rounded-xl text-sm font-extrabold bg-rose-100 text-rose-800 border border-rose-200';
        els.calGapCard.className = 'p-4 rounded-xl bg-rose-50 border border-rose-200';
        els.calGapValue.className = 'text-2xl font-extrabold text-rose-700 mt-1';
        els.calGapDesc.textContent = `사전 예상보다 실제 점수가 ${Math.abs(r.gap)}%p 낮음`;
      } else if (r.gap >= 20) {
        els.calibrationStatusPill.textContent = '과소평가 (Underconfidence) 경향';
        els.calibrationStatusPill.className = 'px-4 py-2 rounded-xl text-sm font-extrabold bg-amber-100 text-amber-800 border border-amber-200';
        els.calGapCard.className = 'p-4 rounded-xl bg-amber-50 border border-amber-200';
        els.calGapValue.className = 'text-2xl font-extrabold text-amber-700 mt-1';
        els.calGapDesc.textContent = `실제 실력이 예상보다 ${r.gap}%p 높음`;
      } else {
        els.calibrationStatusPill.textContent = '✅ 양호한 메타인지 조율 상태';
        els.calibrationStatusPill.className = 'px-4 py-2 rounded-xl text-sm font-extrabold bg-emerald-100 text-emerald-800 border border-emerald-200';
        els.calGapCard.className = 'p-4 rounded-xl bg-emerald-50 border border-emerald-200';
        els.calGapValue.className = 'text-2xl font-extrabold text-emerald-700 mt-1';
        els.calGapDesc.textContent = '예상과 실제 성취도가 오차 ±20%p 이내로 일치';
      }

      els.quadIllusionCount.textContent = `${r.illusionCount}문항`;
      els.quadMismatchCount.textContent = `${r.mismatchCount}문항`;
      els.quadLuckyCount.textContent = `${r.luckyCount}문항`;
      els.quadMasteredCount.textContent = `${r.masteredCount}문항`;

      els.calAiCoachMsg.innerHTML = `
        <strong class="text-teal-300">🤖 AI 메타인지 코치 종합 진단:</strong>
        교재 읽은 직후 예상 정답률은 <strong>${state.preConfidence}%</strong>였으나, 실제 인출 테스트 결과는 <strong>${r.actualPercent}%</strong>로
        <strong class="text-amber-300">${gapSign}</strong>의 메타인지 오차가 발생했습니다.
        특히 1단계 진단에서 "설명할 수 있다(4~5점)"고 답했지만 실제로는 오답을 선택한 <strong>설명 착각 문항(${r.mismatchCount}문항)</strong>과
        100% 확신했으나 틀린 <strong>위험 착각 문항(${r.illusionCount}문항)</strong>을 아래 오답 노트에서 반드시 기전 화살표 순으로 재정리하세요.
      `;

      // 문항별 오답 노트 카드 렌더링
      els.errorNotesContainer.innerHTML = r.itemDetails
        .map((d) => {
          const q = d.question;
          const userChoiceText = q.options[d.ans.selectedOption];
          const correctChoiceText = q.options[q.correctIndex];
          return `
            <div class="bg-white rounded-2xl border-2 ${d.cardBorder} p-5 sm:p-6 shadow-xs">
              <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-slate-100">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="px-2.5 py-1 rounded-lg text-xs font-extrabold border ${d.badgeClass}">${d.badgeLabel}</span>
                  ${
                    d.isCrossMismatch
                      ? `<span class="px-2.5 py-1 rounded-lg text-xs font-extrabold bg-indigo-600 text-white">🔍 1단계 고평가(${d.stage1ConceptScore}점) ↔ 실제 오답 불일치!</span>`
                      : ''
                  }
                </div>
                <span class="text-xs font-semibold text-slate-500">개념: ${q.linkedConceptLabel}</span>
              </div>

              <h4 class="text-sm sm:text-base font-bold text-slate-900 mt-3">${d.idx + 1}. ${q.question}</h4>

              <div class="mt-3 grid grid-cols-1 md:grid-cols-2 gap-3 text-xs">
                <div class="p-3 rounded-xl ${d.isCorrect ? 'bg-emerald-50 border border-emerald-200 text-emerald-900' : 'bg-rose-50 border border-rose-200 text-rose-900'}">
                  <span class="font-extrabold block mb-1">내가 선택한 답 (${d.isCorrect ? '정답' : '오답'}):</span>
                  <span>${d.ans.selectedOption + 1}) ${userChoiceText}</span>
                </div>
                <div class="p-3 rounded-xl bg-teal-50 border border-teal-200 text-teal-950">
                  <span class="font-extrabold block mb-1">교재 기준 정답:</span>
                  <span>${q.correctIndex + 1}) ${correctChoiceText}</span>
                </div>
              </div>

              <div class="mt-3.5 p-3.5 rounded-xl bg-slate-900 text-slate-100 text-xs space-y-2">
                <div>
                  <span class="text-teal-300 font-extrabold">🔗 핵심 기전 인과 도식 (백지 인출 암기용):</span>
                  <div class="mt-1 font-semibold text-white bg-slate-800/90 px-3 py-2 rounded-lg border border-slate-700">${q.causalChain}</div>
                </div>
                <p class="text-slate-300 leading-relaxed"><strong class="text-amber-300">💡 착각 교정 포인트:</strong> ${q.trapNote} (${d.diagnosisText})</p>
              </div>
            </div>
          `;
        })
        .join('');
    }

    // =========================================================================
    // 8. STAGE 3: 사후 재측정, 미니 검증 퀴즈, Before vs After 차트 & 리포트 복사
    // =========================================================================
    function renderStage3Retest() {
      const mod = state.currentModule;
      const confOptions = [
        { key: 'sure', label: '100% 확신' },
        { key: 'unsure', label: '50% 애매함' },
        { key: 'guess', label: '0% 모름' }
      ];

      els.retestQuestionsContainer.innerHTML = mod.retest
        .map((rq, idx) => {
          const ans = state.retestAnswers[rq.id] || {};
          return `
            <div class="p-4 sm:p-5 rounded-xl border border-slate-200 bg-slate-50/40">
              <p class="text-xs sm:text-sm font-bold text-slate-900">${rq.question}</p>
              <div class="mt-3 space-y-2">
                ${rq.options
                  .map((opt, optIdx) => {
                    const checked = ans.selectedOption === optIdx;
                    return `
                      <label class="flex items-start gap-2.5 p-3 rounded-xl border cursor-pointer text-xs sm:text-sm transition ${
                        checked ? 'border-indigo-600 bg-indigo-50/70 font-semibold text-indigo-950' : 'border-slate-200 bg-white text-slate-700 hover:bg-slate-50'
                      }">
                        <input type="radio" name="retest_opt_${rq.id}" value="${optIdx}" class="mt-0.5 accent-indigo-600 retest-opt-radio" data-rid="${rq.id}" ${checked ? 'checked' : ''} />
                        <span>${optIdx + 1}) ${opt}</span>
                      </label>
                    `;
                  })
                  .join('')}
              </div>

              <div class="mt-3 pt-3 border-t border-slate-200/70 flex flex-wrap items-center justify-between gap-2">
                <span class="text-xs font-bold text-slate-600">정답 확신도:</span>
                <div class="flex items-center gap-2">
                  ${confOptions
                    .map((c) => {
                      const isConf = ans.confidence === c.key;
                      return `
                        <label class="cursor-pointer">
                          <input type="radio" name="retest_conf_${rq.id}" value="${c.key}" class="sr-only retest-conf-radio" data-rid="${rq.id}" ${isConf ? 'checked' : ''} />
                          <span class="inline-block px-3 py-1 rounded-lg text-xs font-bold border transition ${
                            isConf ? 'bg-indigo-600 text-white border-indigo-600' : 'bg-white text-slate-600 border-slate-200 hover:bg-slate-100'
                          }">${c.label}</span>
                        </label>
                      `;
                    })
                    .join('')}
                </div>
              </div>
            </div>
          `;
        })
        .join('');

      document.querySelectorAll('.retest-opt-radio').forEach((r) => {
        r.addEventListener('change', (e) => {
          const rid = e.target.dataset.rid;
          state.retestAnswers[rid] = { ...(state.retestAnswers[rid] || {}), selectedOption: Number(e.target.value) };
          els.stage3ValidationMsg.classList.add('hidden');
          renderStage3Retest();
        });
      });

      document.querySelectorAll('.retest-conf-radio').forEach((r) => {
        r.addEventListener('change', (e) => {
          const rid = e.target.dataset.rid;
          state.retestAnswers[rid] = { ...(state.retestAnswers[rid] || {}), confidence: e.target.value };
          els.stage3ValidationMsg.classList.add('hidden');
          renderStage3Retest();
        });
      });
    }

    function evaluateStage3Final() {
      const mod = state.currentModule;
      const allDone = mod.retest.every((rq) => {
        const a = state.retestAnswers[rq.id];
        return a && typeof a.selectedOption === 'number' && Boolean(a.confidence);
      });

      if (!allDone) {
        els.stage3ValidationMsg.classList.remove('hidden');
        showToast('미니 검증 퀴즈 2문항의 답안과 확신도를 모두 선택해 주세요.');
        return;
      }

      let retestCorrect = 0;
      mod.retest.forEach((rq) => {
        if (state.retestAnswers[rq.id].selectedOption === rq.correctIndex) {
          retestCorrect++;
        }
      });

      const beforePred = state.preConfidence;
      const beforeAct = state.quizResults ? state.quizResults.actualPercent : 25;
      const beforeGap = beforeAct - beforePred;

      const afterPred = state.postConfidence;
      const afterAct = Math.round((retestCorrect / mod.retest.length) * 100);
      const afterGap = afterAct - afterPred;

      const absBeforeGap = Math.abs(beforeGap);
      const absAfterGap = Math.abs(afterGap);

      els.beforeGapPill.textContent = `오차 ${beforeGap > 0 ? '+' : ''}${beforeGap}%p`;
      els.barBeforePredTxt.textContent = `${beforePred}%`;
      els.barBeforePred.style.width = `${beforePred}%`;
      els.barBeforeActTxt.textContent = `${beforeAct}%`;
      els.barBeforeAct.style.width = `${beforeAct}%`;

      els.afterGapPill.textContent = `오차 ${afterGap > 0 ? '+' : ''}${afterGap}%p`;
      els.barAfterPredTxt.textContent = `${afterPred}%`;
      els.barAfterPred.style.width = `${afterPred}%`;
      els.barAfterActTxt.textContent = `${afterAct}%`;
      els.barAfterAct.style.width = `${afterAct}%`;

      if (absAfterGap < absBeforeGap) {
        els.finalImprovementBadge.textContent = `메타인지 오차 ${absBeforeGap - absAfterGap}%p 감소 달성!`;
        els.finalImprovementBadge.className = 'px-3.5 py-1.5 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800 border border-emerald-200';
      } else {
        els.finalImprovementBadge.textContent = `사후 조율 오차 ${absAfterGap}%p 기록`;
        els.finalImprovementBadge.className = 'px-3.5 py-1.5 rounded-full text-xs font-extrabold bg-teal-100 text-teal-800 border border-teal-200';
      }

      els.stage3FinalDashboard.classList.remove('hidden');
      els.stage3FinalDashboard.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      showToast('최종 Before vs After 메타인지 변화 리포트가 생성되었습니다!');
    }

    // =========================================================================
    // 9. 이벤트 바인딩 & 시연용 자동 응답 / 초기화
    // =========================================================================
    els.btnSampleMuscle.addEventListener('click', () => {
      loadSampleTextbook('muscle');
      showToast('샘플1: 근육의 구조와 기능 교재를 불러왔습니다.');
    });

    els.btnSampleHf.addEventListener('click', () => {
      loadSampleTextbook('hf');
      showToast('샘플2: 좌심부전과 우심부전 병태생리 교재를 불러왔습니다.');
    });

    els.textbookInput.addEventListener('input', (e) => {
      els.textbookCharCount.textContent = `${e.target.value.length}자 입력됨`;
    });

    els.btnAnalyzeTextbook.addEventListener('click', () => {
      const txt = els.textbookInput.value.trim();
      if (txt.length < 20) {
        showToast('분석할 교재 내용을 20자 이상 입력해 주세요.');
        return;
      }
      // 샘플 텍스트와 동일하면 프리셋 유지, 수정/직접 입력 시 동적 파싱 엔진 가동
      if (txt === SAMPLE_TEXTBOOKS.muscle.content.trim()) {
        loadSampleTextbook('muscle');
      } else if (txt === SAMPLE_TEXTBOOKS.hf.content.trim()) {
        loadSampleTextbook('hf');
      } else {
        state.activeSampleKey = 'custom';
        state.currentModule = buildDynamicModuleFromCustomText(txt);
        state.surveyAnswers = {};
        state.quizAnswers = {};
        state.quizResults = null;
        state.retestAnswers = {};
        els.stage1ResultCard.classList.add('hidden');
        els.stage2FeedbackSection.classList.add('hidden');
        els.stage3FinalDashboard.classList.add('hidden');
        els.analysisModeBadge.textContent = '사용자 입력 교재 실시간 AI 개념 추출 완료';
        renderStage1Content();
      }
      showToast('교재 핵심 개념 및 맞춤형 진단 문항이 생성되었습니다!');
    });

    els.preConfidenceSlider.addEventListener('input', (e) => {
      state.preConfidence = Number(e.target.value);
      els.preConfidenceDisplay.textContent = `${state.preConfidence}%`;
    });

    els.btnSubmitStage1.addEventListener('click', evaluateStage1Diagnosis);

    els.overrideTierSelect.addEventListener('change', (e) => {
      state.assignedTier = e.target.value;
      state.quizAnswers = {};
      state.quizResults = null;
      els.stage2FeedbackSection.classList.add('hidden');
      showToast(`배정 난이도가 '${e.target.options[e.target.selectedIndex].text}'로 변경되었습니다.`);
    });

    els.btnGoStage2.addEventListener('click', () => {
      state.currentStage = 2;
      renderStage2Quiz();
      updateStepperUI();
    });

    els.btnSubmitStage2.addEventListener('click', gradeStage2Quiz);

    els.btnGoStage3.addEventListener('click', () => {
      state.currentStage = 3;
      renderStage3Retest();
      updateStepperUI();
    });

    els.postConfidenceSlider.addEventListener('input', (e) => {
      state.postConfidence = Number(e.target.value);
      els.postConfidenceDisplay.textContent = `${state.postConfidence}%`;
    });

    els.reflectionRatioSlider.addEventListener('input', (e) => {
      const retrieval = Number(e.target.value);
      const read = 100 - retrieval;
      state.retrievalRatio = retrieval;
      els.ratioReadLabel.textContent = `📖 전공 서적 읽기: ${read}%`;
      els.ratioRetrievalLabel.textContent = `🧠 백지 인출 복습: ${retrieval}%`;
    });

    els.btnSubmitStage3.addEventListener('click', evaluateStage3Final);

    els.btnCopyReport.addEventListener('click', async () => {
      const r = state.quizResults || { actualPercent: 25, gap: -55, illusionCount: 2, mismatchCount: 2 };
      const reflectionText = els.reflectionIllusion.value.trim() || '교재 속 기전 화살표(→) 흐름을 백지에 직접 인출하며 익숙함의 착각을 교정함.';
      const report = [
        `[NurseMeta AI — 교재 기반 맞춤형 메타인지 학습 리포트]`,
        `1. 학습 교재 주제: ${state.currentModule.title}`,
        `2. 사전 진단(Before): 예상 정답률 ${state.preConfidence}% vs 실제 퀴즈 정답률 ${r.actualPercent}% (오차 ${r.gap > 0 ? '+' : ''}${r.gap}%p)`,
        `   - 위험 착각(100% 확신+오답): ${r.illusionCount}문항 / 1단계 고평가 불일치: ${r.mismatchCount}문항`,
        `3. 사후 재측정(After): 학습 후 예상 정답률 ${state.postConfidence}% (백지 인출 복습 계획 비중: ${state.retrievalRatio}%)`,
        `4. 자기 성찰 기록: ${reflectionText}`
      ].join('\n');

      try {
        await navigator.clipboard.writeText(report);
        showToast('학습 산출물 리포트가 클립보드에 복사되었습니다!');
      } catch {
        showToast('클립보드 복사가 차단되었습니다. 브라우저 권한을 확인해 주세요.');
      }
    });

    // 상단 스텝바 내비게이션 클릭
    els.stepNavBtns.forEach((btn) => {
      btn.addEventListener('click', () => {
        const targetStep = Number(btn.dataset.stepNav);
        if (targetStep === 2) {
          renderStage2Quiz();
        } else if (targetStep === 3) {
          renderStage3Retest();
        }
        state.currentStage = targetStep;
        updateStepperUI();
      });
    });

    // 시연용 자동 응답 버튼 (현재 단계에 맞춰 현실적인 과대평가 -> 교정 시나리오 자동 입력)
    els.btnDemoFill.addEventListener('click', () => {
      const mod = state.currentModule;
      if (state.currentStage === 1) {
        // 익숙함 착각 시나리오: 개념 이해는 높게 체크하고 역채점 문항(q5)도 높게 체크
        state.surveyAnswers = { q1: 4, q2: 2, q3: 2, q4: 2, q5: 5 };
        state.preConfidence = 80;
        els.preConfidenceSlider.value = 80;
        els.preConfidenceDisplay.textContent = '80%';
        renderStage1Content();
        evaluateStage1Diagnosis();
      } else if (state.currentStage === 2) {
        const qs = mod.quizzes[state.assignedTier].questions;
        qs.forEach((q, i) => {
          if (i === 0) {
            state.quizAnswers[q.id] = { selectedOption: q.correctIndex, confidence: 'sure' };
          } else if (i === 1 || i === 2) {
            state.quizAnswers[q.id] = { selectedOption: (q.correctIndex + 1) % 4, confidence: 'sure' };
          } else {
            state.quizAnswers[q.id] = { selectedOption: (q.correctIndex + 2) % 4, confidence: 'unsure' };
          }
        });
        renderStage2Quiz();
        gradeStage2Quiz();
      } else if (state.currentStage === 3) {
        mod.retest.forEach((rq) => {
          state.retestAnswers[rq.id] = { selectedOption: rq.correctIndex, confidence: 'sure' };
        });
        state.postConfidence = 90;
        els.postConfidenceSlider.value = 90;
        els.postConfidenceDisplay.textContent = '90%';
        els.reflectionIllusion.value =
          '교재를 눈으로 여러 번 읽으며 용어가 낯익다는 이유만으로 기전 순서까지 완벽히 안다고 착각하고 있었다. 백지에 인과 화살표를 직접 그려보니 빠뜨린 중간 단계가 명확히 드러났다.';
        renderStage3Retest();
        evaluateStage3Final();
      }
    });

    // 전체 초기화 버튼
    els.btnResetAll.addEventListener('click', () => {
      state.currentStage = 1;
      state.preConfidence = 80;
      els.preConfidenceSlider.value = 80;
      els.preConfidenceDisplay.textContent = '80%';
      state.postConfidence = 85;
      els.postConfidenceSlider.value = 85;
      els.postConfidenceDisplay.textContent = '85%';
      els.reflectionIllusion.value = '';
      loadSampleTextbook('muscle');
      updateStepperUI();
      showToast('모든 학습 데이터가 초기 상태로 리셋되었습니다.');
    });

    // 초기 실행
    loadSampleTextbook('muscle');
    updateStepperUI();
  </script>
</body>
</html>
