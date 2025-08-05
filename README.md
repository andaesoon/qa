# qa
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI 속초 여행 플래너</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7fafc;
        }
        .summary-box {
            background-color: #e0f2fe;
            border-left: 4px solid #3b82f6;
        }
    </style>
</head>
<body class="bg-gray-100 min-h-screen p-4 flex flex-col items-center">
    <!-- Main Container -->
    <div class="bg-white rounded-3xl shadow-xl p-6 w-full max-w-4xl mb-8">
        <!-- App Header -->
        <header class="text-center mb-6">
            <h1 class="text-4xl font-extrabold text-blue-900 mb-2">AI 속초 여행 플래너 🗺️</h1>
            <p class="text-lg text-gray-600">현재 위치를 고려하여 맞춤형 동선을 제안해 드립니다.</p>
        </header>

        <!-- Main Content Area -->
        <div id="content-area" class="flex flex-col gap-6">
            <!-- User Input Section -->
            <div class="bg-gray-50 p-4 rounded-xl shadow-sm">
                <label for="user-prompt" class="block text-sm font-medium text-gray-700 mb-2">
                    어디서 무엇을 할까요? (예: "속초 해수욕장 근처에서 점심 먹고 다음 코스 추천해 줘")
                </label>
                <textarea id="user-prompt" class="w-full h-24 p-4 mb-2 rounded-xl border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" placeholder="속초에서 하고 싶은 것을 입력하세요."></textarea>
                
                <!-- Input fields for travel style, number of people, and budget -->
                <div class="flex flex-col sm:flex-row gap-4 mb-4">
                    <div class="w-full sm:w-1/3">
                        <label for="travel-style" class="block text-sm font-medium text-gray-700 mb-1">
                            여행 스타일 (예: 혼자, 커플, 가족)
                        </label>
                        <input type="text" id="travel-style" class="w-full p-2 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="혼자, 커플, 친구, 가족 등">
                    </div>
                    <div class="w-full sm:w-1/3">
                        <label for="num-people" class="block text-sm font-medium text-gray-700 mb-1">
                            함께하는 사람 수 (숫자만 입력)
                        </label>
                        <input type="number" id="num-people" class="w-full p-2 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="예: 2">
                    </div>
                    <div class="w-full sm:w-1/3">
                        <label for="budget-per-person" class="block text-sm font-medium text-gray-700 mb-1">
                            1인당 예상 경비 (원)
                        </label>
                        <input type="number" id="budget-per-person" class="w-full p-2 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="예: 100000">
                    </div>
                </div>

                <button id="get-plan-btn" class="w-full bg-blue-600 text-white font-bold py-2 rounded-full shadow-lg hover:bg-blue-700 transition-colors">
                    계획 생성
                </button>
            </div>

            <!-- AI Response Section -->
            <div id="ai-response-area" class="summary-box p-4 rounded-xl hidden">
                <p class="font-semibold text-gray-800 mb-2">AI의 추천 동선:</p>
                <div id="plan-loading" class="flex items-center gap-2 text-gray-600 hidden">
                    <svg class="animate-spin h-5 w-5 text-blue-600" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                    </svg>
                    <span>추천 동선을 생성 중입니다...</span>
                </div>
                <div id="plan-output" class="text-gray-700"></div>
            </div>

            <!-- Placeholder for Map -->
            <div class="mt-4 text-center">
                <a id="map-link" href="https://www.google.com/maps/search/속초" target="_blank" class="bg-yellow-500 text-white font-bold py-3 px-8 rounded-full shadow-lg hover:bg-yellow-600 transition-colors inline-flex items-center">
                    <svg class="w-5 h-5 mr-2" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd"></path></svg>
                    지도에서 위치 확인
                </a>
            </div>
        </div>
    </div>

    <!-- App internal message box -->
    <div id="message-box" class="fixed bottom-8 right-8 z-50 bg-gray-800 text-white p-4 rounded-xl shadow-lg transition-all duration-300 opacity-0 transform translate-y-4">
        메시지가 여기에 표시됩니다.
    </div>

    <!-- JavaScript Logic -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // =========================================================
            // DOM Elements
            // =========================================================
            const userPromptInput = document.getElementById('user-prompt');
            const travelStyleInput = document.getElementById('travel-style');
            const numPeopleInput = document.getElementById('num-people');
            const budgetInput = document.getElementById('budget-per-person');
            const getPlanBtn = document.getElementById('get-plan-btn');
            const aiResponseArea = document.getElementById('ai-response-area');
            const planLoading = document.getElementById('plan-loading');
            const planOutput = document.getElementById('plan-output');
            const messageBox = document.getElementById('message-box');
            const mapLink = document.getElementById('map-link');

            // =========================================================
            // Functions
            // =========================================================

            // Function to display messages in a custom message box
            const showMessage = (message, duration = 3000) => {
                messageBox.textContent = message;
                messageBox.classList.remove('opacity-0', 'translate-y-4');
                messageBox.classList.add('opacity-100', 'translate-y-0');
                setTimeout(() => {
                    messageBox.classList.remove('opacity-100', 'translate-y-0');
                    messageBox.classList.add('opacity-0', 'translate-y-4');
                }, duration);
            };

            // **(수정) AI 응답에서 장소 이름을 추출하는 함수**
            const parsePlaceNames = (text) => {
                const placeNames = new Set();
                const lines = text.split('\n');

                // 다양한 패턴으로 장소 이름 추출
                const patterns = [
                    /"([^"]+)"/,         // 큰따옴표 안의 이름
                    /'([^']+)'/,         // 작은따옴표 안의 이름
                    /:\s*([^,]+)/,       // 콜론 뒤의 이름
                    /^\d+\.\s*([^,]+)/,  // 숫자 목록 뒤의 이름
                    /([가-힣\s\w]+)(?:에서|으로|까지|을)/, // '~에서/으로/까지/을' 앞의 이름
                ];

                lines.forEach(line => {
                    patterns.forEach(pattern => {
                        const match = line.match(pattern);
                        if (match && match[1]) {
                            const name = match[1].trim();
                            // '속초'라는 단어가 포함된 경우 장소로 간주하지 않음
                            if (name && !name.includes('속초') && !name.includes('이동 시간')) {
                                placeNames.add(name);
                            }
                        }
                    });
                });
                console.log("Parsed places:", Array.from(placeNames));
                return Array.from(placeNames);
            };

            // Function to update the Google Maps link
            const updateMapLink = (placeNames) => {
                const baseMapsUrl = 'https://www.google.com/maps/search/?api=1&query=';
                const searchQuery = placeNames.join('+and+'); // Combine place names
                const finalUrl = `${baseMapsUrl}${encodeURIComponent(searchQuery)}+속초`;
                mapLink.href = finalUrl;
            };

            // Function to call Gemini API and get a trip plan
            const getAITripPlan = async (prompt, travelStyle, numPeople, budget) => {
                // Check if the user input is empty
                if (!prompt.trim()) {
                    showMessage('원하는 여행 계획을 입력해주세요.');
                    return;
                }

                aiResponseArea.classList.remove('hidden');
                planLoading.classList.remove('hidden');
                planOutput.innerHTML = '';
                
                const finalPrompt = `너는 속초 여행을 전문적으로 계획해 주는 AI 비서야. 사용자가 요청하는 내용을 바탕으로 속초의 맛집, 관광지, 카페 등을 추천해 줘. 동선과 이동 시간을 상세하게 포함하여 자연스럽게 설명해 줘. 
                다음은 사용자의 요청과 추가 정보야. 이 정보를 모두 고려하여 300자 내외로 자연스럽게 답변해 줘.
                사용자 요청: "${prompt}"
                여행 스타일: "${travelStyle}"
                인원: "${numPeople}"
                1인당 예상 경비: "${budget}원"`;
                
                let chatHistory = [];
                chatHistory.push({ role: "user", parts: [{ text: finalPrompt }] });

                const payload = { contents: chatHistory };
                const apiKey = "AIzaSyCWpt1uxNSdV2B_QKV5B1G7Vd6osT3xCIc"; // 요청하신 API 키를 직접 삽입했습니다.
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;
                
                let retries = 0;
                const maxRetries = 5;
                const delay = 1000;

                while (retries < maxRetries) {
                    try {
                        const response = await fetch(apiUrl, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify(payload)
                        });
                        
                        if (!response.ok) {
                            console.error(`API response failed with status: ${response.status}`);
                            if (response.status === 429) {
                                console.warn(`API rate limit exceeded. Retrying in ${delay * Math.pow(2, retries)}ms...`);
                                throw new Error('Rate limit exceeded');
                            }
                            const errorText = await response.text();
                            throw new Error(`HTTP error! status: ${response.status}, message: ${errorText}`);
                        }

                        const result = await response.json();
                        
                        planLoading.classList.add('hidden');

                        if (result.candidates && result.candidates.length > 0 && result.candidates[0].content && result.candidates[0].content.parts && result.candidates[0].content.parts.length > 0) {
                            const plan = result.candidates[0].content.parts[0].text;
                            planOutput.innerHTML = plan.replace(/\n/g, '<br>');

                            // Parse the plan text and update the map link
                            const recommendedPlaces = parsePlaceNames(plan);
                            if (recommendedPlaces.length > 0) {
                                updateMapLink(recommendedPlaces);
                            } else {
                                updateMapLink(['속초']); // Fallback to general Sokcho search
                            }

                        } else {
                            planOutput.textContent = '계획 생성에 실패했습니다. API 응답이 올바르지 않습니다.';
                            console.error('API response was not as expected', result);
                            updateMapLink(['속초']);
                        }
                        return; // Exit the function on success
                    } catch (error) {
                        retries++;
                        console.error(`Error calling Gemini API. Retry attempt ${retries}:`, error);
                        if (retries < maxRetries) {
                            await new Promise(res => setTimeout(res, delay * Math.pow(2, retries)));
                        } else {
                            planLoading.classList.add('hidden');
                            planOutput.textContent = 'API 호출 중 오류가 발생했습니다. 잠시 후 다시 시도해 주세요.';
                            console.error('Max retries exceeded with error:', error);
                            updateMapLink(['속초']);
                        }
                    }
                }
            };

            // =========================================================
            // Event Listeners
            // =========================================================
            getPlanBtn.addEventListener('click', () => {
                getAITripPlan(userPromptInput.value, travelStyleInput.value, numPeopleInput.value, budgetInput.value);
            });

            userPromptInput.addEventListener('keydown', (event) => {
                if (event.key === 'Enter' && !event.shiftKey) {
                    event.preventDefault();
                    getAITripPlan(userPromptInput.value, travelStyleInput.value, numPeopleInput.value, budgetInput.value);
                }
            });
        });
    </script>
</body>
</html>
