### 개요

집밥의 민족 프로젝트에서 [Kakao Map API](https://apis.map.kakao.com/web/guide/) 를 사용해서 사용자 위치 기반 지도 표시 기능을 구현했습니다.

이 글은 카카오 API 이용 지도 표시 기능을 되짚어보며 구현 내용을 정리하기위해서 작성되었습니다.



<br/>

### 카카오 환경설정

카카오 맵 API를 이용하기위해서는 키를 발급받아야 합니다.

키 발급 및 설정은  https://apis.map.kakao.com/web/guide/ [Kakao Map API 준비하기 - 키 발급 과정] 을 참고했습니다.

이때, **JavaScript SDK 도메인** 은 키를 사용할 웹사이트 즉, 지도 API를 이용할 웹사이트 도메인을 등록해야합니다.

테스트 서버에서 개발 후 배포 시 배포서버의 도메인으로 변경 혹은 추가가 필요합니다.

![js_sdk](https://github.com/user-attachments/assets/e6c2c400-4a8e-44a1-a896-3d4c0937ff2d)

<br/>

### API 설정 (ViewFridge.jsp)

카카오 맵을 불러올 페이지 jsp에 실제 지도를 그리는 Javascript API를 불러오기 위해서 스크립트를 작성합니다.

```jsx
<script type="text/javascript" src="//dapi.kakao.com/v2/maps/sdk.js?appkey=발급받은 APP KEY&libraries=services,clusterer,drawing"></script>
```

libraries 코드의 경우 카카오 맵에서 추가로 사용할 라이브러리를 지정하는 부분입니다. 

추후 라이브러리 설정부분에서 자세히 설명합니다.

<br/>

### Kakao Map API 로 불러온 지도 설정 (ViewFridge.js)

카카오 맵 api를 불러왔으면 js를 이용해 지도를 띄우고 다양할 설정을 할 수 있습니다.

```jsx
/**
 * 주변 마트 지도 표시 
 */
document.addEventListener('DOMContentLoaded', function() {

    const prevBtn = document.querySelector('.mart_header .btn_wrap .left').parentElement;
    const nextBtn = document.querySelector('.mart_header .btn_wrap .right').parentElement;

    const mapItemsPerPage = 5;
    let mapCurrentPage = 0;
    let mapMartItems = [];
    let mapTotalPages = 0;

    const mapContainer = document.getElementById('map');

    // 사용자 위치 가져오기
    if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(function(position) {
            initMap(position.coords.latitude, position.coords.longitude);
        }, function() {
            // 위치 가져오기 실패 시 기본 위치
            initMap(37.61369203924935, 127.0296065739101);
        });
    } else {
        initMap(37.61369203924935, 127.0296065739101);
    }

	function initMap(lat, lng) {
	    const map = new kakao.maps.Map(mapContainer, {
	        center: new kakao.maps.LatLng(lat, lng),
	        level: 3
	    });

	    const allOverlays = [];

		// 사용자 위치
	    const userMarker = new kakao.maps.Marker({
	        map: map,
	        position: new kakao.maps.LatLng(lat, lng)
	    });

	    const userOverlay = new kakao.maps.CustomOverlay({
	        content: `<div class="custom-overlay user-overlay">
	                    <div class="place_info">
	                        <span class="place_name">내 위치</span>
	                    </div>
	                  </div>`,
	        map: map,
	        position: userMarker.getPosition(),
	        yAnchor: 2.3
	    });

	    userOverlay.setMap(null);
	    allOverlays.push(userOverlay);

		// 마커 클릭시 기존 켜져있던 오버레이 끄기
	    kakao.maps.event.addListener(userMarker, 'click', function() {
	        allOverlays.forEach(ov => ov.setMap(null)); 
	        userOverlay.setMap(map); 
	    });

	    userMarker.overlay = userOverlay;

	    const ps = new kakao.maps.services.Places(map);
	    ps.categorySearch('MT1', placesSearchCB, { location: map.getCenter() });

	    function placesSearchCB(data, status) {
	        if (status === kakao.maps.services.Status.OK) {
	            data.forEach(place => displayMarker(place, map));
	            renderMartBox(data);
	        }
	    }

	    function displayMarker(place, map) {
	        const marker = new kakao.maps.Marker({
	            map: map,
	            position: new kakao.maps.LatLng(place.y, place.x)
	        });

	        const overlay = new kakao.maps.CustomOverlay({
	            content: `<div class="custom-overlay">
	                        <div class="place_info">
	                            <span class="place_name">${place.place_name}</span>
	                            <span class="place_distance">거리: ${(Number(place.distance)/1000).toFixed(1)}km</span>
	                        </div>
	                      </div>`,
	            map: map,
	            position: marker.getPosition(),
	            yAnchor: 1.9
	        });

	        overlay.setMap(null);
	        allOverlays.push(overlay);

	        kakao.maps.event.addListener(marker, 'click', function() {
	            allOverlays.forEach(ov => ov.setMap(null)); 
	            overlay.setMap(map); 
	        });

	        marker.overlay = overlay;
	    }
	}

	// 마트 리스트 렌더링 
    function renderMartBox(martList) {
        const container = document.querySelector('.mart_list');
        container.innerHTML = '';

        martList.sort((a,b)=> Number(a.distance) - Number(b.distance));

        martList.forEach(place => {
            const li = document.createElement('li');
            const martBox = document.createElement('div');
            martBox.className = 'mart_box';
            const martTxt = document.createElement('div');
            martTxt.className = 'mart_txt';

            const spanName = document.createElement('span');
            spanName.textContent = place.place_name;

            const ping = document.createElement('div');
            ping.className = 'ping';
            const img = document.createElement('img');
            img.src = '/images/fridge/location.png';
            const pDistance = document.createElement('p');
            pDistance.textContent = `${(Number(place.distance)/1000).toFixed(1)}km`;

            ping.append(img, pDistance);
            martTxt.append(spanName, ping);
            martBox.appendChild(martTxt);
            li.appendChild(martBox);
            container.appendChild(li);
        });

        mapMartItems = Array.from(container.querySelectorAll('li'));
        mapTotalPages = Math.ceil(mapMartItems.length / mapItemsPerPage);
        mapCurrentPage = 0;
        renderPage(mapCurrentPage);
    }

    function renderPage(page) {
        mapMartItems.forEach(item => item.style.display = 'none');
        const start = page * mapItemsPerPage;
        const end = start + mapItemsPerPage;
        mapMartItems.slice(start, end).forEach(item => item.style.display = 'block');

        prevBtn.classList.toggle('dimmed', page === 0);
        nextBtn.classList.toggle('dimmed', page === mapTotalPages - 1);
    }

    prevBtn.onclick = () => { if(mapCurrentPage>0){ mapCurrentPage--; renderPage(mapCurrentPage); } };
    nextBtn.onclick = () => { if(mapCurrentPage<mapTotalPages-1){ mapCurrentPage++; renderPage(mapCurrentPage); } };

});

```

initMap 은 지도를 표시하는 함수입니다.  
<br/>
현재 사용자의 위도, 경도 (lat, lng) 를 기준으로 지도를 표시합니다.
`new kakao.maps.Map(container, options);` 코드를 통해 지도를 생성하고 객체를 리턴합니다. 
options 의 경우 center 값은 필수적으로 필요합니다.

```jsx
function initMap(lat, lng) {
	    const map = new kakao.maps.Map(mapContainer, {
	        center: new kakao.maps.LatLng(lat, lng),
	        level: 3
	    });

	    const allOverlays = [];

		// 사용자 위치
	    const userMarker = new kakao.maps.Marker({
	        map: map,
	        position: new kakao.maps.LatLng(lat, lng)
	    });

	    const userOverlay = new kakao.maps.CustomOverlay({
	        content: `<div class="custom-overlay user-overlay">
	                    <div class="place_info">
	                        <span class="place_name">내 위치</span>
	                    </div>
	                  </div>`,
	        map: map,
	        position: userMarker.getPosition(),
	        yAnchor: 2.3
	    });

	    userOverlay.setMap(null);
	    allOverlays.push(userOverlay);

		// 마커 클릭시 기존 켜져있던 오버레이 끄기
	    kakao.maps.event.addListener(userMarker, 'click', function() {
	        allOverlays.forEach(ov => ov.setMap(null)); 
	        userOverlay.setMap(map); 
	    });

	    userMarker.overlay = userOverlay;

	    const ps = new kakao.maps.services.Places(map);
	    ps.categorySearch('MT1', placesSearchCB, { location: map.getCenter() });

	    function placesSearchCB(data, status) {
	        if (status === kakao.maps.services.Status.OK) {
	            data.forEach(place => displayMarker(place, map));
	            renderMartBox(data);
	        }
	    }

	    function displayMarker(place, map) {
	        const marker = new kakao.maps.Marker({
	            map: map,
	            position: new kakao.maps.LatLng(place.y, place.x)
	        });

	        const overlay = new kakao.maps.CustomOverlay({
	            content: `<div class="custom-overlay">
	                        <div class="place_info">
	                            <span class="place_name">${place.place_name}</span>
	                            <span class="place_distance">거리: ${(Number(place.distance)/1000).toFixed(1)}km</span>
	                        </div>
	                      </div>`,
	            map: map,
	            position: marker.getPosition(),
	            yAnchor: 1.9
	        });

	        overlay.setMap(null);
	        allOverlays.push(overlay);

	        kakao.maps.event.addListener(marker, 'click', function() {
	            allOverlays.forEach(ov => ov.setMap(null)); 
	            overlay.setMap(map); 
	        });

	        marker.overlay = overlay;
	    }
	}
```
  
<br/>

### Kakao Map API 추가 라이브러리

앞서 api 이용 스크립트 작성 시, libraries 사용을 위해 &libraries 코드를 작성했습니다.

```jsx
<script type="text/javascript" src="//dapi.kakao.com/v2/maps/sdk.js?appkey=발급받은 APP KEY&libraries=services,clusterer,drawing"></script>
```
[Kakao Map API 지도라이브러리](https://apis.map.kakao.com/web/guide/) 설명에 의하면 세가지 라이브러리가 존재합니다.


- `clusterer`: 마커를 클러스터링 할 수 있는 [클러스터러](https://apis.map.kakao.com/web/documentation/#MarkerClusterer) 라이브러리
- `services`: [장소 검색](https://apis.map.kakao.com/web/documentation/#services_Places)과 [주소-좌표 변환](https://apis.map.kakao.com/web/documentation/#services_Geocoder) 을 할 수 있는 [services](https://apis.map.kakao.com/web/documentation/#services) 라이브러리
- `drawing`: 지도 위에 마커와 그래픽스 객체를 쉽게 그릴 수 있게 그리기 모드를 지원하는 [drawing](https://apis.map.kakao.com/web/documentation/#drawing) 라이브러리

집밥의 민족 프로젝트에서는 `services`라이브러리를 사용했습니다.  

<br/>

[services 라이브러리]

근처 마트 검색을 위해 services 라이브러리를 사용했습니다.

장소 검색 객체를 생성하고 categorySearch 함수를 호출해 장소를 검색합니다.

‘MT1’은 대형마트를 의미하는 코드입니다.

대형마트 외 장소검색 파라미터는 [카테고리 코드](https://apis.map.kakao.com/web/documentation/#CategoryCode) 를 통해 확인할 수 있습니다.

```jsx
	   // ViewFridge.js > initMap 함수 내부 코드
	   
	    const ps = new kakao.maps.services.Places(map); //장소 검색 객체 생성
	    ps.categorySearch('MT1', placesSearchCB, { location: map.getCenter() }); //대형 마트 검색

	    function placesSearchCB(data, status) {
	        if (status === kakao.maps.services.Status.OK) {
	            data.forEach(place => displayMarker(place, map));
	            renderMartBox(data);
	        }
	    }
```