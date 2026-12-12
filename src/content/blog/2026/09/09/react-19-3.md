---
title: "React 19.3"
author: React 팀
date: 2026/09/09
description: React 19.3에는 View Transitions, Fragment Refs, browser(), Trusted Types 등의 새로운 기능이 추가되었습니다.
---

2026년 9월 9일, [React 팀](/community/team)

---

<Intro>

React 19.3이 npm에 공개되었습니다!

</Intro>


[작년](/blog/2025/04/23/react-labs-view-transitions-activity-and-more)에 React에 새로 추가될 실험적 API로 View Transitions와 Fragment Refs를 소개했습니다. 이제 두 기능 모두 React 19.3에서 안정 버전이 되었음을 발표하게 되어 기쁩니다!

이 글에서는 두 기능이 어떻게 동작하는지 살펴보고, 이번 릴리스의 다른 주목할 만한 변경 사항도 다룹니다.

<InlineToc />

---

## 새로운 React 기능 {/*new-react-features*/}

### View Transitions {/*view-transition*/}

새로운 `<ViewTransition>` 컴포넌트를 사용하면 브라우저의 [View Transition API](https://developer.mozilla.org/ko/docs/Web/API/View_Transition_API)를 이용해 엘리먼트가 나타나거나, 사라지거나, 이동하거나, 크기가 바뀔 때 애니메이션을 적용할 수 있습니다. [작년](/blog/2025/04/23/react-labs-view-transitions-activity-and-more#view-transitions)에 실험적 API로 소개했으며, 19.3에서 안정 버전이 되어 바로 사용할 수 있습니다.

UI의 일부에 애니메이션을 적용하려면 `<ViewTransition>`으로 감싸세요.

```js
import { ViewTransition } from 'react';

{isShowing && (
  <ViewTransition>
    <Component />
  </ViewTransition>
)}
```

이제 [Transition](/reference/react/useTransition)으로 표시된 업데이트가 자식 컴포넌트의 스타일을 바꾸거나 `ViewTransition`을 마운트 또는 마운트 해제할 때마다 React가 그 업데이트에 애니메이션을 적용합니다.

{/*
Updates outside of a Transition don't trigger animations, as those are meant to be urgent and reflected immediately in the UI. State updates inside of [startTransition](/reference/react/startTransition), a [`<Suspense>`](/reference/react/Suspense) reveal, or an update from [`useDeferredValue`](/reference/react/useDeferredValue) all cause a View Transition to animate.
*/}

React는 트리가 어떻게 바뀌었는지에 따라 실행할 애니메이션을 선택합니다.

- **enter**: `<ViewTransition>`이 추가됩니다.
- **exit**: `<ViewTransition>`이 제거됩니다.
- **update**: `<ViewTransition>`의 자식이 스타일이나 콘텐츠를 바꿉니다.
- **share**: 이름이 지정된 `<ViewTransition>`이 한 곳에서 제거되고 다른 곳에 추가됩니다.

Transition으로 표시되지 않은 업데이트는 긴급하며 UI에 즉시 반영되어야 하므로 애니메이션을 일으키지 않는다는 점에 유의하세요. [startTransition](/reference/react/startTransition) 내부의 State 업데이트, [`<Suspense>`](/reference/react/Suspense)의 콘텐츠 표시, [`useDeferredValue`](/reference/react/useDeferredValue)로 인한 업데이트는 모두 View Transition 애니메이션을 일으킵니다.

다음은 간단한 enter/exit 애니메이션 예시입니다.

<Sandpack>

```js src/Video.js hidden
function Thumbnail({video, children}) {
  return (
    <div
      aria-hidden="true"
      tabIndex={-1}
      className={`thumbnail ${video.image}`}
    />
  );
}

export function Video({video}) {
  return (
    <div className="video">
      <div className="link">
        <Thumbnail video={video}></Thumbnail>
        <div className="info">
          <div className="video-title">{video.title}</div>
          <div className="video-description">{video.description}</div>
        </div>
      </div>
    </div>
  );
}
```

```js
import { ViewTransition, useState, startTransition } from 'react';
import { Video } from './Video';
import videos from './data';

export default function Component() {
  const [showItem, setShowItem] = useState(false);

  return (
    <>
      <button
        onClick={() => {
          startTransition(() => {
            setShowItem((prev) => !prev);
          });
        }}>
        {showItem ? '➖' : '➕'}
      </button>

      {showItem && (
        <ViewTransition>
          <Video video={videos[0]} />
        </ViewTransition>
      )}
    </>
  );
}
```

```js src/data.js hidden
export default [
  {
    id: '1',
    title: 'First video',
    description: 'Video description',
    image: 'blue',
  },
];
```

```css
#root {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 200px;
}
button {
  border: none;
  border-radius: 50%;
  width: 50px;
  height: 50px;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #f0f8ff;
  color: white;
  font-size: 20px;
  cursor: pointer;
  transition: background-color 0.3s, border 0.3s;
}
button:hover {
  border: 2px solid #ccc;
  background-color: #e0e8ff;
}
.thumbnail {
  position: relative;
  aspect-ratio: 16 / 9;
  display: flex;
  overflow: hidden;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  border-radius: 0.5rem;
  outline-offset: 2px;
  width: 8rem;
  vertical-align: middle;
  background-color: #ffffff;
  background-size: cover;
  user-select: none;
}
.thumbnail.blue {
  background-image: conic-gradient(at top right, #c76a15, #087ea4, #2b3491);
}
.video {
  display: flex;
  flex-direction: row;
  gap: 0.75rem;
  align-items: center;
  margin-top: 1em;
}
.video .link {
  display: flex;
  flex-direction: row;
  flex: 1 1 0;
  gap: 0.125rem;
  outline-offset: 4px;
  cursor: pointer;
}
.video .info {
  display: flex;
  flex-direction: column;
  justify-content: center;
  margin-left: 8px;
  gap: 0.125rem;
}
.video .info:hover {
  text-decoration: underline;
}
.video-title {
  font-size: 15px;
  line-height: 1.25;
  font-weight: 700;
  color: #23272f;
}
.video-description {
  color: #5e687e;
  font-size: 13px;
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

기본적으로 `<ViewTransition>`은 부드러운 크로스 페이드로 애니메이션합니다. [View Transition 클래스](/reference/react/ViewTransition#view-transition-class)를 전달하고 CSS로 애니메이션을 정의해 애니메이션 종류별로 직접 설정하거나, [이벤트 Props](/reference/react/ViewTransition#view-transition-event)(`onEnter`, `onExit`, `onShare`, `onUpdate`)와 [Web Animations API](https://developer.mozilla.org/ko/docs/Web/API/Web_Animations_API)를 사용해 명령형으로 애니메이션을 실행할 수 있습니다.

{/*
There are a couple of rules to keep in mind. A `<ViewTransition>` only animates on enter and exit if it's the first thing rendered in its subtree, before any DOM node, and each shared `name` must be unique across your app at any given time. See [Troubleshooting](/reference/react/ViewTransition#troubleshooting) for the details.
 */}

현재 `<ViewTransition>`은 DOM에서만 동작합니다. React Native와 다른 플랫폼 지원도 작업 중입니다.

자세한 내용은 [`<ViewTransition>` 문서](/reference/react/ViewTransition)를 참고하세요.

---

#### `addTransitionType` {/*add-transition-type*/}

같은 State 업데이트라도 사용할 애니메이션을 다르게 설정하고 싶을 때가 있습니다. 예를 들어 캐러셀에서 세 번째 슬라이드로 _앞으로_ 이동할 때는 슬라이드가 오른쪽에서 왼쪽으로 움직이고, _뒤로_ 이동할 때는 왼쪽에서 오른쪽으로 움직여야 합니다. 두 동작 모두 currentSlide를 3으로 설정하는데도 말입니다.

State 업데이트와 함께 `addTransitionType`을 호출하면 특정 View Transition의 애니메이션을 설정할 수 있습니다. 이를 통해 특정 Transition이 일어난 _원인_에 대한 정보를 더할 수 있습니다.

```js {3,10}
function nextSlide() {
  startTransition(() => {
    addTransitionType('next');
    setCurrentSlide(c => c + 1);
  });
}

function previousSlide() {
  startTransition(() => {
    addTransitionType('previous');
    setCurrentSlide(c => c - 1);
  });
}
```

그런 다음 해당 Transition 타입에 따라 서로 다른 애니메이션을 지정할 수 있습니다.

```js
<ViewTransition
  enter={{
    'next': 'from-right',
    'previous': 'from-left',
  }}
  exit={{
    'next': 'to-left',
    'previous': 'to-right',
  }}
>
  <Page />
</ViewTransition>
```

다음은 예시입니다.

<Sandpack>

```js src/Video.js hidden
function Thumbnail({video, children}) {
  return (
    <div
      aria-hidden="true"
      tabIndex={-1}
      className={`thumbnail ${video.image}`}
    />
  );
}

export function Video({video}) {
  return (
    <div className="video">
      <div className="link">
        <Thumbnail video={video}></Thumbnail>
        <div className="info">
          <div className="video-title">{video.title}</div>
          <div className="video-description">{video.description}</div>
        </div>
      </div>
    </div>
  );
}
```

```js
import {
  ViewTransition,
  addTransitionType,
  useState,
  startTransition,
  Fragment
} from 'react';
import { Video } from './Video';
import videos from './data';
import './animations.css';

export default function Component() {
  const [selected, setSelected] = useState(0)
  const video = videos[selected];

  return (
    <>
      <div className="button-container">
        <button
          onClick={() => {
            startTransition(() => {
              addTransitionType('previous');
              setSelected(c => c > 0 ? c - 1 : videos.length - 1 )
            });
          }}>
          ⬅️
        </button>
        <button
          onClick={() => {
            startTransition(() => {
              addTransitionType('next');
              setSelected(c => c + 1 < videos.length ? c + 1 : 0)
            });
          }}>
          ➡️
        </button>
      </div>

      <ViewTransition
        key={video.id}
        enter={{
          'next': 'from-right',
          'previous': 'from-left'
        }}
        exit={{
          'next': 'to-left',
          'previous': 'to-right'
        }}
      >
        <Video video={video} />
      </ViewTransition>
    </>
  );
}
```

```js src/data.js hidden
export default [
  {
    id: '1',
    title: 'First video',
    description: 'Video description',
    image: 'blue',
  },
  {
    id: '2',
    title: 'Second video',
    description: 'Video description',
    image: 'red',
  },
  {
    id: '3',
    title: 'Third video',
    description: 'Video description',
    image: 'green',
  },
  {
    id: '4',
    title: 'Fourth video',
    description: 'Video description',
    image: 'purple',
  },
  {
    id: '5',
    title: 'Fifth video',
    description: 'Video description',
    image: 'yellow',
  },
  {
    id: '6',
    title: 'Sixth video',
    description: 'Video description',
    image: 'gray',
  },
];
```

```css src/animations.css
::view-transition-old(*),
::view-transition-new(*) {
  animation-duration: 250ms;
  animation-timing-function: cubic-bezier(0.22, 1, 0.36, 1);
}

::view-transition-new(.from-right) {
  --offset: 100%;
  animation-name: slide-in;
}

::view-transition-new(.from-left) {
  --offset: -100%;
  animation-name: slide-in;
}

::view-transition-old(.to-right) {
  --offset: 100%;
  animation-name: slide-out;
}

::view-transition-old(.to-left) {
  --offset: -100%;
  animation-name: slide-out;
}

@keyframes slide-in {
  from {
    transform: translateX(var(--offset));
    opacity: 0;
  }
}

@keyframes slide-out {
  to {
    transform: translateX(var(--offset));
    opacity: 0;
  }
}
```

```css src/styles.css
#root {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 200px;
}
button {
  border: none;
  border-radius: 50%;
  width: 50px;
  height: 50px;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #f0f8ff;
  color: white;
  font-size: 20px;
  cursor: pointer;
  transition: background-color 0.3s, border 0.3s;
}
button:hover {
  border: 2px solid #ccc;
  background-color: #e0e8ff;
}
.button-container {
  display: flex;
  gap: 8px;
}
.thumbnail {
  position: relative;
  aspect-ratio: 16 / 9;
  display: flex;
  overflow: hidden;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  border-radius: 0.5rem;
  outline-offset: 2px;
  width: 8rem;
  vertical-align: middle;
  background-color: #ffffff;
  background-size: cover;
  user-select: none;
}
.thumbnail.blue {
  background-image: conic-gradient(at top right, #c76a15, #087ea4, #2b3491);
}

.thumbnail.red {
  background-image: conic-gradient(at top right, #c76a15, #a6423a, #2b3491);
}

.thumbnail.green {
  background-image: conic-gradient(at top right, #c76a15, #388f7f, #2b3491);
}

.thumbnail.purple {
  background-image: conic-gradient(at top right, #c76a15, #575fb7, #2b3491);
}

.thumbnail.yellow {
  background-image: conic-gradient(at top right, #c76a15, #FABD62, #2b3491);
}

.thumbnail.gray {
  background-image: conic-gradient(at top right, #c76a15, #4E5769, #2b3491);
}

.video {
  display: flex;
  flex-direction: row;
  gap: 0.75rem;
  align-items: center;
  margin-top: 1em;
}
.video .link {
  display: flex;
  flex-direction: row;
  flex: 1 1 0;
  gap: 0.125rem;
  outline-offset: 4px;
}
.video .info {
  display: flex;
  flex-direction: column;
  justify-content: center;
  margin-left: 8px;
  gap: 0.125rem;
}
.video-title {
  font-size: 15px;
  line-height: 1.25;
  font-weight: 700;
  color: #23272f;
}
.video-description {
  color: #5e687e;
  font-size: 13px;
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

React는 모든 Transition 타입을 브라우저의 [view transition type](https://www.w3.org/TR/css-view-transitions-2/#active-view-transition-pseudo-examples)으로도 엘리먼트에 추가하므로 CSS에서 `:active-view-transition-type(...)`으로 애니메이션 범위를 지정할 수 있습니다.

자세한 내용은 [`addTransitionType` 문서](/reference/react/addTransitionType)를 참고하세요.

---

#### Suspense로 Fallback, 이미지, 폰트에 애니메이션 적용하기 {/*animating-fallbacks-images-and-fonts-with-suspense*/}

React View Transitions에서 가장 흥미로운 점 중 하나는 Suspense와 통합된다는 것입니다.

Suspense 경계를 `<ViewTransition>`으로 감싸면 자식을 보여줄 때 애니메이션을 적용할 수 있습니다.

```js
<ViewTransition>
  <Suspense fallback={<Loading />}>
    <Component />
  </Suspense>
</ViewTransition>
```

자식의 로딩이 끝나면 React는 Fallback에서 최종 콘텐츠로 바뀌는 **update** 애니메이션을 실행합니다.

다음은 예시입니다. ➕를 눌러 처음 렌더링될 때 지연되는 LazyVideo를 렌더링해 보세요.

<Sandpack>

```js src/Video.js hidden
import { ViewTransition } from 'react';

function Thumbnail({video, children}) {
  return (
    <div
      aria-hidden="true"
      tabIndex={-1}
      className={`thumbnail ${video.image}`}
    />
  );
}

export function Video({video}) {
  return (
    <div className="video">
      <div className="link">
        <Thumbnail video={video}></Thumbnail>
        <div className="info">
          <div className="video-title">{video.title}</div>
          <div className="video-description">{video.description}</div>
        </div>
      </div>
    </div>
  );
}

export function VideoPlaceholder() {
  const video = {image: 'loading'};
  return (
    <div className="video">
      <div className="link">
        <Thumbnail video={video}></Thumbnail>
        <div className="info">
          <div className="video-title loading" />
          <div className="video-description loading" />
        </div>
      </div>
    </div>
  );
}
```

```js
import { Suspense, useState, startTransition, use, ViewTransition } from 'react';
import { Video, VideoPlaceholder } from './Video';
import { fetchVideo } from './data';

export default function Component() {
  const [showItem, setShowItem] = useState(false);

  return (
    <>
      <button
        onClick={() => {
          startTransition(() => {
            setShowItem((prev) => !prev);
          });
        }}
      >
        {showItem ? '➖' : '➕'}
      </button>

      {showItem && (
        <ViewTransition>
          <Suspense fallback={<VideoPlaceholder />}>
            <LazyVideo />
          </Suspense>
        </ViewTransition>
      )}
    </>
  );
}

function LazyVideo() {
  const video = use(fetchVideo());

  return <Video video={video} />;
}
```


```js src/data.js hidden
let cache = null;

export function fetchVideo() {
  if (!cache) {
    cache = new Promise((resolve) => {
      setTimeout(() => {
        resolve({
          id: '1',
          title: 'First video',
          description: 'Video description',
          image: 'blue',
        });
      }, 1000);
    });
  }
  return cache;
}
```

```css
::view-transition-old(*),
::view-transition-new(*) {
  /* animation-duration: 750ms; */
  /* animation-timing-function: cubic-bezier(0.22, 1, 0.36, 1); */
}
#root {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 200px;
}
button {
  border: none;
  border-radius: 50%;
  width: 50px;
  height: 50px;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #f0f8ff;
  color: white;
  font-size: 20px;
  cursor: pointer;
  transition: background-color 0.3s, border 0.3s;
}
button:hover {
  border: 2px solid #ccc;
  background-color: #e0e8ff;
}
.thumbnail {
  position: relative;
  aspect-ratio: 16 / 9;
  display: flex;
  overflow: hidden;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  border-radius: 0.5rem;
  outline-offset: 2px;
  width: 8rem;
  vertical-align: middle;
  background-color: #ffffff;
  background-size: cover;
  user-select: none;
}
.thumbnail.blue {
  background-image: conic-gradient(at top right, #c76a15, #087ea4, #2b3491);
}
.loading {
  background-image: linear-gradient(
    90deg,
    rgba(173, 216, 230, 0.3) 25%,
    rgba(135, 206, 250, 0.5) 50%,
    rgba(173, 216, 230, 0.3) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  z-index: 999;
}
@keyframes shimmer {
  0% {
    background-position: -200% 0;
  }
  100% {
    background-position: 200% 0;
  }
}
.video {
  display: flex;
  flex-direction: row;
  gap: 0.75rem;
  align-items: center;
  margin-top: 1em;
}
.video .link {
  display: flex;
  flex-direction: row;
  flex: 1 1 0;
  gap: 0.125rem;
  outline-offset: 4px;
}
.video .info {
  display: flex;
  flex-direction: column;
  justify-content: center;
  margin-left: 8px;
  gap: 0.125rem;
}
.video-title {
  font-size: 15px;
  line-height: 1.25;
  font-weight: 700;
  color: #23272f;
}
.video-title.loading {
  height: 20px;
  width: 80px;
  border-radius: 0.5rem;
}
.video-description {
  color: #5e687e;
  font-size: 13px;
  border-radius: 0.5rem;
}
.video-description.loading {
  height: 15px;
  width: 100px;
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

이 방식도 동작하지만, 영상이 이미 로드된 뒤에도 다시 보여줄 때마다 영상이 나타나고 사라지는 애니메이션이 실행된다는 것을 알 수 있습니다. (Fallback이 처음 표시될 때 페이드 인되는 것도 눈치챘을 수 있습니다.)

일반적으로 Suspense 애니메이션은 꼭 필요한 곳에만 사용하고, 원래라면 즉시 나타날 캐시된 UI에는 사용하지 않는 것이 가장 좋습니다.

Suspense와 함께 애니메이션을 적용할 때 좋은 UX를 위한 몇 가지 원칙은 다음과 같습니다.

- Fallback은 _애니메이션 없이_ 즉시 나타나야 합니다.
- Fallback은 _애니메이션과 함께_ 최종 콘텐츠로 바뀌어야 합니다.
- 지연되지 않는 자식은 _애니메이션 없이_ 즉시 나타나야 합니다.

이렇게 하면 이미 로드된 경우에는 앱이 빠르게 반응하고, Fallback에서 최종 콘텐츠로 바뀌는 순간에만 애니메이션을 사용해 전환을 더 매끄럽게 만들 수 있습니다.

위 예시를 고치려면 update를 제외한 모든 애니메이션을 끄면 됩니다.

```js {1}
<ViewTransition update="auto" default="none">
  <Suspense fallback={<Fallback />}>
    <Component />
  </Suspense>
</ViewTransition>
```

이제 어떻게 동작하는지 확인해 보겠습니다.

<Sandpack>

```js src/Video.js hidden
import { ViewTransition } from 'react';

function Thumbnail({video, children}) {
  return (
    <div
      aria-hidden="true"
      tabIndex={-1}
      className={`thumbnail ${video.image}`}
    />
  );
}

export function Video({video}) {
  return (
    <div className="video">
      <div className="link">
        <Thumbnail video={video}></Thumbnail>
        <div className="info">
          <div className="video-title">{video.title}</div>
          <div className="video-description">{video.description}</div>
        </div>
      </div>
    </div>
  );
}

export function VideoPlaceholder() {
  const video = {image: 'loading'};
  return (
    <div className="video">
      <div className="link">
        <Thumbnail video={video}></Thumbnail>
        <div className="info">
          <div className="video-title loading" />
          <div className="video-description loading" />
        </div>
      </div>
    </div>
  );
}
```

```js
import { Suspense, useState, startTransition, use, ViewTransition } from 'react';
import { Video, VideoPlaceholder } from './Video';
import { fetchVideo } from './data';

export default function Component() {
  const [showItem, setShowItem] = useState(false);

  return (
    <>
      <button
        onClick={() => {
          startTransition(() => {
            setShowItem((prev) => !prev);
          });
        }}
      >
        {showItem ? '➖' : '➕'}
      </button>

      {showItem && (
        <ViewTransition update="auto" default="none">
          <Suspense fallback={<VideoPlaceholder />}>
            <LazyVideo />
          </Suspense>
        </ViewTransition>
      )}
    </>
  );
}

function LazyVideo() {
  const video = use(fetchVideo());

  return <Video video={video} />;
}
```


```js src/data.js hidden
let cache = null;

export function fetchVideo() {
  if (!cache) {
    cache = new Promise((resolve) => {
      setTimeout(() => {
        resolve({
          id: '1',
          title: 'First video',
          description: 'Video description',
          image: 'blue',
        });
      }, 1000);
    });
  }
  return cache;
}
```

```css
::view-transition-old(*),
::view-transition-new(*) {
  /* animation-duration: 5000ms; */
  /* animation-timing-function: cubic-bezier(0.22, 1, 0.36, 1); */
}
#root {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 200px;
}
button {
  border: none;
  border-radius: 50%;
  width: 50px;
  height: 50px;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #f0f8ff;
  color: white;
  font-size: 20px;
  cursor: pointer;
  transition: background-color 0.3s, border 0.3s;
}
button:hover {
  border: 2px solid #ccc;
  background-color: #e0e8ff;
}
.thumbnail {
  position: relative;
  aspect-ratio: 16 / 9;
  display: flex;
  overflow: hidden;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  border-radius: 0.5rem;
  outline-offset: 2px;
  width: 8rem;
  vertical-align: middle;
  background-color: #ffffff;
  background-size: cover;
  user-select: none;
}
.thumbnail.blue {
  background-image: conic-gradient(at top right, #c76a15, #087ea4, #2b3491);
}
.loading {
  background-image: linear-gradient(
    90deg,
    rgba(173, 216, 230, 0.3) 25%,
    rgba(135, 206, 250, 0.5) 50%,
    rgba(173, 216, 230, 0.3) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  z-index: 999;
}
@keyframes shimmer {
  0% {
    background-position: -200% 0;
  }
  100% {
    background-position: 200% 0;
  }
}
.video {
  display: flex;
  flex-direction: row;
  gap: 0.75rem;
  align-items: center;
  margin-top: 1em;
}
.video .link {
  display: flex;
  flex-direction: row;
  flex: 1 1 0;
  gap: 0.125rem;
  outline-offset: 4px;
}
.video .info {
  display: flex;
  flex-direction: column;
  justify-content: center;
  margin-left: 8px;
  gap: 0.125rem;
}
.video-title {
  font-size: 15px;
  line-height: 1.25;
  font-weight: 700;
  color: #23272f;
}
.video-title.loading {
  height: 20px;
  width: 80px;
  border-radius: 0.5rem;
}
.video-description {
  color: #5e687e;
  font-size: 13px;
  border-radius: 0.5rem;
}
.video-description.loading {
  height: 15px;
  width: 100px;
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

버튼을 누르면 Fallback이 즉시 나타나므로 UI가 사용자 동작에 빠르게 반응한다는 느낌을 줍니다. 또한 영상이 한 번 로드된 후에는 토글이 즉시 이루어집니다.

원하는 효과에 따라 사용할 수 있는 다른 패턴도 있습니다. 자세한 내용은 [Suspense와 함께 애니메이션 적용하기](/reference/react/ViewTransition#animating-from-suspense-content) 문서를 참고하세요.

---

View Transitions는 Fallback에 애니메이션을 적용하는 것 외에도, 이미지나 폰트가 로드되는 동안 Suspense를 일으키도록 선택하는 방법이 되기도 합니다.

이렇게 하면 이미지나 폰트가 로드가 끝나는 대로 깜빡이며 나타나는 브라우저의 기본 동작을 피하고, 컴포넌트의 모든 리소스를 고려한 조율된 로딩 순서를 만들 수 있습니다.

이미지나 폰트가 로드되는 동안 Suspense를 일으키려면 `<ViewTransition>`으로 감싸세요.

```js
<ViewTransition>
  <Suspense fallback={<Fallback />}>
    <img src={imageSrc} />

    <style href={fontSrc} precedence="default">
      {`@font-face {
        font-family: 'Fancy';
        src: url(${fontSrc}) format('truetype');
        font-display: swap;
      }`}
    </style>
  </Suspense>
</ViewTransition>
```

다음은 데이터, 이미지, 폰트가 모두 로드될 때까지 지연되는 컴포넌트 예시입니다.


<Sandpack>

```js
import { ViewTransition, Suspense, use, useState, startTransition } from 'react';
import { fetchQuote } from './data.js';
import { freshStylesheetUrl, freshImageUrl } from './resources.js';
import { ProfileCard, ProfileCardLoading } from './ProfileCard.js';
import { VanillaProfileCard } from './VanillaProfileCard.js';

export default function App() {
  const [resources, setResources] = useState(null);
  return (
    <>
      <button
        onClick={() => {
          startTransition(() => {
            setResources({
              quotePromise: fetchQuote(),
              stylesheet: freshStylesheetUrl(),
              image: freshImageUrl(),
            });
          });
        }}>
        Show profile
      </button>

      {resources && (
        <ViewTransition update='auto' default='none'>
          <Suspense fallback={<ProfileCardLoading />}>
            <ProfileCard resources={resources} />
          </Suspense>
        </ViewTransition>
      )}

      <hr />

      <VanillaProfileCard />
    </>
  );
}
```

```js src/ProfileCard.js
import { use } from 'react';

export function ProfileCard({ resources }) {
  const quote = use(resources.quotePromise);
  return (
    <>
      <link rel="stylesheet" href={resources.stylesheet} precedence="default" />
      <div className="profile-card">
        <img src={resources.image} alt="Jack Pope" width={80} height={80} />
        <div>
          <p className="name">Jack Pope</p>
          <p className="bio">{quote}</p>
        </div>
      </div>
    </>
  );
}

export function ProfileCardLoading() {
  return (
    <div className="profile-card">
      <div className="avatar-placeholder" />
      <div>
        <p className="name name-placeholder">&nbsp;</p>
        <p className="bio bio-placeholder">&nbsp;</p>
      </div>
    </div>
  );
}
```


```js src/VanillaProfileCard.js
import { useRef } from 'react';
import { fetchQuote } from './data.js';
import { freshStylesheetUrl, freshImageUrl } from './resources.js';

export function VanillaProfileCard() {
  const ref = useRef(null);
  async function show() {
    const quote = await fetchQuote();
    const doc = ref.current.contentWindow.document;
    doc.open();
    doc.write(`
      <style>
        body { margin: 0; font-family: sans-serif; }
        img { object-fit: cover; }
        .profile-card { display: flex; gap: 12px; align-items: center; }
        .profile-card img { border-radius: 50%; background: #dfe3e9; }
        .name { margin: 0 0 4px; font-family: 'Caveat', sans-serif; font-size: 22px; line-height: 28px; font-weight: bold; }
        .bio { margin: 0; font-family: 'Caveat', sans-serif; font-size: 20px; line-height: 26px; }
      </style>
      <div class="profile-card">
        <img src="${freshImageUrl()}" alt="Jack Pope" width="80" height="80" />
        <div>
          <p class="name">Jack Pope</p>
          <p class="bio">${quote}</p>
        </div>
      </div>
      <link rel="stylesheet" href="${freshStylesheetUrl()}">
    `);
    doc.close();
  }
  return (
    <>
      <button onClick={show}>Show profile (without React)</button>
      <iframe ref={ref} title="Vanilla profile card" className="vanilla-frame" />
    </>
  );
}
```

```js src/resources.js hidden
// Add a unique parameter so the resources aren't cached,
// and every run shows the loading state.
export function freshStylesheetUrl() {
  return (
    'https://fonts.googleapis.com/css2?family=Caveat&display=swap' +
    '&t=' +
    Date.now()
  );
}

export function freshImageUrl() {
  return 'https://react.dev/images/team/jack-pope.jpg?t=' + Date.now();
}
```

```js src/data.js hidden
// Note: the way you would do data fetching depends on
// the framework that you use together with Suspense.

export async function fetchQuote() {
  // Add a fake delay to make waiting noticeable.
  await new Promise((resolve) => {
    setTimeout(resolve, 250);
  });
  return 'The best way to predict the future is to invent it.';
}
```

```css
#root {
  min-height: 320px;
}
button {
  margin-right: 8px;
}
hr {
  margin: 16px 0;
}
img {
  object-fit: cover;
}
.profile-card {
  display: flex;
  gap: 12px;
  align-items: center;
  margin-top: 1em;
}
.profile-card img {
  border-radius: 50%;
  background: #dfe3e9;
}
.name {
  margin: 0 0 4px;
  font-family: 'Caveat', sans-serif;
  font-size: 22px;
  line-height: 28px;
  font-weight: bold;
}
.bio {
  margin: 0;
  font-family: 'Caveat', sans-serif;
  font-size: 20px;
  line-height: 26px;
}
.profile-card img {
  display: block;
}
.avatar-placeholder {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: #dfe3e9;
}
.name-placeholder,
.bio-placeholder {
  border-radius: 4px;
  background: #dfe3e9;
  color: transparent;
}
.name-placeholder {
  width: 90px;
}
.bio-placeholder {
  width: 220px;
}
.vanilla-frame {
  display: block;
  margin-top: 1em;
  border: none;
  width: 100%;
  height: 110px;
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

이미지, 폰트, 스타일시트 로딩을 기다리는 방법에 대한 자세한 내용은 [Suspense 문서](/reference/react/Suspense#waiting-for-a-font-to-load)를 참고하세요.

---

### Fragment Refs {/*fragment-refs*/}

이벤트 리스너를 연결하거나, 화면 노출 여부를 관찰하거나, 포커스를 옮기는 등 컴포넌트의 DOM 노드를 저수준에서 제어해야 할 때는 보통 ref를 사용할 수 있습니다. 하지만 다음과 같이 ref를 쓰기 어려운 상황도 있습니다.

- 단일 부모 없이 여러 형제 요소를 렌더링하는 컴포넌트
- `ref` Prop을 다른 엘리먼트에 전달하지 않는 컴포넌트

```js
function Component() {
  // How can we work with the list of DOM nodes rendered by this component?
  return (
    {posts.map(post => (
      <Heading key={post.id}>
        {post.title}
      </Heading>
    ))}
  )
}
```

ref를 달기 위해 래퍼 `<div>`를 추가하는 방법이 통할 때도 있지만, 컴포넌트의 스타일이나 레이아웃에 영향을 줄 수 있습니다. 게다가 컴포넌트가 `ref` Prop을 노출하지 않는다면 그렇게 하도록 컴포넌트를 수정해야 하는데, 직접 관리하지 않는 라이브러리의 컴포넌트라면 불가능할 수도 있습니다.

Fragment Refs는 무엇을 렌더링하든 모든 React 컴포넌트에서 동작하는, 자주 쓰이는 DOM 메서드의 제한된 집합을 제공해 이 문제를 해결합니다.

19.3에서는 [`<Fragment>`](/reference/react/Fragment)에 ref를 직접 전달해 사용할 수 있습니다. 이 ref는 `FragmentInstance`를 제공하며, 이를 통해 Fragment의 DOM 자식을 다룰 수 있습니다.

```js {2,5-6,10}
function Component() {
  const fragmentRef = useRef(null);

  useEffect(() => {
    const fragmentInstance = fragmentRef.current;
    fragmentInstance.focus();
  }, []);

  return (
    <Fragment ref={fragmentRef}>
      {posts.map(post => (
        <Heading key={post.id}>
          {post.title}
        </Heading>
      ))}
    </Fragment>
  )
}
```

`FragmentInstance`는 자식의 DOM 구조를 바꾸지 않고 자식의 DOM을 _하나의 그룹으로_ 다룹니다.

- `addEventListener`, `removeEventListener`, `dispatchEvent`는 첫 번째 레벨 자식의 이벤트를 관리합니다.
- `focus`, `focusLast`, `blur`는 중첩된 자식 사이에서 깊이 우선으로 포커스를 이동합니다.
- `observeUsing`과 `unobserveUsing`은 `IntersectionObserver`나 `ResizeObserver`를 연결합니다.
- `getClientRects`, `getRootNode`, `compareDocumentPosition`, `scrollIntoView`로 Fragment의 첫 번째 레벨 자식을 측정하고 스크롤할 수 있습니다.

따라서 Fragment Refs를 사용하면 다른 컴포넌트의 내부를 수정하거나 이미 만들어 내는 DOM 구조를 바꾸지 않고도 그 컴포넌트에 동작을 붙일 수 있습니다.

이 예시는 자식이 뷰포트에 들어오거나 나갈 때마다 실행되는 `onChange` Prop을 가진 `InView` 컴포넌트를 보여줍니다.

<Sandpack>

```js src/App.js active
import { useState } from 'react';
import Card from './Card';
import InView from './InView';

export default function App() {
  const [isVisible, setIsVisible] = useState(true);

  return (
    <div className={isVisible ? 'page visible' : 'page'}>
      <div className="filler">Scroll down</div>

      <InView onChange={setIsVisible}>
        <Card title="First section" />
        <Card title="Second section" />
      </InView>

      <div className="filler">Scroll up</div>
    </div>
  );
}
```

```js src/Card.js
export default function Card({ title }) {
  return <div className="card">{title}</div>;
}
```

```js src/InView.js
import {
  Fragment,
  useRef,
  useLayoutEffect,
} from 'react';

export default function InView({ onChange, children }) {
  const fragmentRef = useRef(null);

  useLayoutEffect(() => {
    const visibleElements = new Set();
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach(e => {
          if (e.isIntersecting) {
            visibleElements.add(e.target);
          } else {
            visibleElements.delete(e.target);
          }
        });
        onChange(visibleElements.size > 0);
      }
    );
    const fragmentInstance = fragmentRef.current;
    fragmentInstance.observeUsing(observer);
    return () => {
      fragmentInstance.unobserveUsing(observer);
    };
  }, [onChange]);

  return (
    <Fragment ref={fragmentRef}>
      {children}
    </Fragment>
  );
}
```

```css
.page {
  transition: background 0.3s;
}

.page.visible {
  background: #d4edda;
}

.filler {
  height: 500px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #aaa;
  font-size: 14px;
}

.card {
  padding: 16px;
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  margin: 8px 16px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  font-weight: 600;
  font-size: 14px;
}
```


```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

단일 부모 DOM 엘리먼트가 없고 `Card`가 `ref` Prop을 노출하지 않는데도 `InView`가 자식에 동작을 추가할 수 있다는 점에 주목하세요.

Fragment Refs 사용법에 대한 자세한 내용은 [`<Fragment>` 문서](/reference/react/Fragment)를 참고하세요.

---

## 새로운 React DOM 기능 {/*new-react-dom-features*/}

### `browser` {/*browser*/}

앱이 서버 렌더링을 사용한다면 컴포넌트는 서로 다른 두 환경에서 렌더링됩니다.

- 서버에서는 초기 HTML을 만들기 위해 컴포넌트를 렌더링합니다.
- 클라이언트에서는 그 HTML에 이벤트 핸들러를 연결하기 위해 컴포넌트를 렌더링합니다.

대부분의 경우 컴포넌트는 클라이언트의 첫 렌더링 결과와 일치하는 HTML을 만들 수 있어야 합니다. 그래야 올바르게 Hydration되면서도 사용자가 첫 로딩에서 최대한 많은 콘텐츠를 볼 수 있습니다.

하지만 드물게 컴포넌트가 서버에서 의미 있는 UI를 만들 수 없는 경우가 있습니다. 예를 들어 `localStorage` 같은 브라우저 전용 API에 의존하거나, 브라우저의 로컬 시간대를 읽을 수도 있습니다. 이런 경우에는 해당 컴포넌트를 서버 렌더링에서 아예 제외하고 싶을 수 있습니다.

이전에는 Effect에서 업데이트하는 State를 사용하거나 `window` 같은 브라우저 API가 있는지 확인하는 방법을 썼을 것입니다.

```js
function Component() {
  const [mounted, setMounted] = useState(false);

  useEffect(() => {
    setMounted(true)
  }, [])

  // ...
}

function Component() {
  const isBrowser = typeof window !== 'undefined';

  // ...
}
```

19.3부터 React는 이 기법을 위한 정식 API를 제공합니다.

컴포넌트는 `use(browser())`를 호출해 서버 사이드 렌더링에서 제외될 수 있습니다.

```js {5}
import { use } from 'react';
import { browser } from 'react-dom';

function Component() {
  use(browser());

  // ...
}
```

이렇게 하면 서버에서는 Suspense가 일어나지만, 클라이언트에서는 _일어나지 않습니다_. 서버 사이드 렌더링 중에는 가장 가까운 Suspense 경계의 Fallback이 HTML에 표시됩니다. 컴포넌트가 클라이언트에서 Hydration되면 `use(browser())`는 지연되지 않으므로 컴포넌트가 평소처럼 렌더링을 계속할 수 있습니다.

다음은 기기의 로컬 시간대를 렌더링하는 컴포넌트 예시입니다. **Reload**를 눌러 초기 HTML이 표시된 다음 클라이언트에서 React가 처음 렌더링하는 과정을 확인해 보세요.

<Sandpack>

```js
import { Suspense, use } from 'react';
import { browser } from 'react-dom';

function TimeZone() {
  use(browser());
  const timeZone = new Intl.DateTimeFormat().resolvedOptions().timeZone;

  return <p>{timeZone}</p>
}

export default function App() {
  return (
    <>
      <p>Your current time zone is:</p>
      <Suspense fallback="Loading...">
        <TimeZone />
      </Suspense>
    </>
  );
}
```


```js src/Document.js hidden
import App from './App.js';

export default function Document() {
  return (
    <html lang="en">
      <head>
        <title>Event details</title>
        <style>{`
          h1 { font-size: 24px; margin-top: 0; }
        `}</style>
      </head>
      <body>
        <App />
      </body>
    </html>
  );
}
```

```js src/index.js hidden
import { hydrateRoot } from 'react-dom/client';
import { renderToReadableStream } from 'react-dom/server';
import Document from './Document.js';
import { flushReadableStreamToFrame } from './demo-helpers.js';
import './styles.css';

async function main(frame) {
  const stream = await renderToReadableStream(<Document />);
  await flushReadableStreamToFrame(stream, frame);

  // Wait so both the fallback and hydrated content are visible.
  await new Promise(resolve => setTimeout(resolve, 1200));
  hydrateRoot(frame.contentDocument, <Document />);
}

main(document.getElementById('preview'));
```

```js src/demo-helpers.js hidden
export async function flushReadableStreamToFrame(readable, frame) {
  const doc = frame.contentWindow.document;
  const decoder = new TextDecoder();
  const reader = readable.getReader();

  while (true) {
    const {done, value} = await reader.read();
    if (done) {
      break;
    }
    doc.write(decoder.decode(value, {stream: true}));
  }

  doc.write(decoder.decode());
  doc.close();
}
```

```html public/index.html hidden
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Conditional browser rendering</title>
</head>
<body>
  <iframe id="preview" title="Rendered page"></iframe>
</body>
</html>
```

```css src/styles.css hidden
iframe {
  width: 100%;
  height: 240px;
  border: 0;
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

TimeZone은 서버에서 지연되므로 초기 HTML에는 Suspense Fallback이 포함됩니다. 약간의 인위적인 지연 후 React가 페이지를 Hydration하면 컴포넌트가 브라우저에서 평소처럼 렌더링됩니다.

따라서 서버 렌더링 중에 의미 있는 UI를 만들 수 없는 컴포넌트에서 `browser`를 사용하면 로딩 상태에 Suspense를 활용할 수 있고, 렌더링할 준비가 될 때까지 지연되는 다른 컴포넌트와 함께 동작하도록 만들 수 있습니다.

---

다른 `use` 호출과 마찬가지로 `use(browser())`는 조건문 안이나 조기 반환 뒤에서도 호출할 수 있습니다. 덕분에 Prop의 값 같은 조건에 따라 서버 렌더링에서 제외되는 컴포넌트나 커스텀 Hook을 작성할 수 있습니다.

다음은 위와 같은 예시인데, 이번에는 TimeZone 컴포넌트가 초기 HTML에 렌더링할 수 있는 기본값을 선택적으로 받습니다.

<Sandpack>

```js
import { Suspense, use } from 'react';
import { browser } from 'react-dom';

function TimeZone({ defaultValue }) {
  if (defaultValue) {
    return <p>{defaultValue}</p>;
  }

  use(browser());
  const localTimeZone = new Intl.DateTimeFormat().resolvedOptions().timeZone;

  return <p>{localTimeZone}</p>
}

export default function App() {
  return (
    <>
      <div>
        <p>The event's time zone is:</p>
        <TimeZone defaultValue='America/New_York' />
      </div>

      <hr />

      <div>
        <p>Your current time zone is:</p>
        <Suspense fallback="Loading...">
          <TimeZone />
        </Suspense>
      </div>
    </>
  );
}
```


```js src/Document.js hidden
import App from './App.js';

export default function Document() {
  return (
    <html lang="en">
      <head>
        <title>Event details</title>
        <style>{`
          h1 { font-size: 24px; margin-top: 0; }
        `}</style>
      </head>
      <body>
        <App />
      </body>
    </html>
  );
}
```

```js src/index.js hidden
import { hydrateRoot } from 'react-dom/client';
import { renderToReadableStream } from 'react-dom/server';
import Document from './Document.js';
import { flushReadableStreamToFrame } from './demo-helpers.js';
import './styles.css';

async function main(frame) {
  const stream = await renderToReadableStream(<Document />);
  await flushReadableStreamToFrame(stream, frame);

  // Wait so both the fallback and hydrated content are visible.
  await new Promise(resolve => setTimeout(resolve, 1200));
  hydrateRoot(frame.contentDocument, <Document />);
}

main(document.getElementById('preview'));
```

```js src/demo-helpers.js hidden
export async function flushReadableStreamToFrame(readable, frame) {
  const doc = frame.contentWindow.document;
  const decoder = new TextDecoder();
  const reader = readable.getReader();

  while (true) {
    const {done, value} = await reader.read();
    if (done) {
      break;
    }
    doc.write(decoder.decode(value, {stream: true}));
  }

  doc.write(decoder.decode());
  doc.close();
}
```

```html public/index.html hidden
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Conditional browser rendering</title>
</head>
<body>
  <iframe id="preview" title="Rendered page"></iframe>
</body>
</html>
```

```css src/styles.css hidden
iframe {
  width: 100%;
  height: 240px;
  border: 0;
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

기본값이 주어지지 않은 두 번째 경우에만 TimeZone이 지연된다는 점에 주목하세요.

이 패턴의 또 다른 유용한 예는 `useQuery` 같은 데이터 가져오기 Hook을 서버 렌더링에서 제외하되, (서버 컴포넌트나 프레임워크의 로더 함수 등에서) 쿼리의 초기 데이터가 전달된 경우에는 제외하지 않는 것입니다.

```js {3}
function useBrowserQuery(query, options) {
  if (options.initialData === undefined) {
    use(browser());
  }

  return useQuery(query, options);
}

function ProductDetails({ productId, initialData }) {
  const product = useBrowserQuery(`/api/products/${productId}`, {
    initialData,
  });

  return <h1>{product.name}</h1>;
}
```

이제 ProductDetails 컴포넌트는 서버 렌더링 중에 `initialData`를 받으면 HTML에 포함될 수 있습니다. 그렇지 않으면 브라우저에서 렌더링될 때까지 지연되며, 그때 `useQuery`가 평소처럼 데이터를 가져오거나 캐시에서 읽을 수 있습니다.

`browser`에 대해 더 알아보려면 [문서를 확인하세요](/reference/react-dom/browser).

---

### Trusted Types 지원 {/*trusted-types-support*/}

React 19.3은 DOM 기반 XSS 공격을 막는 데 도움이 되는 보안 기능인 브라우저의 [Trusted Types API](https://developer.mozilla.org/ko/docs/Web/API/Trusted_Types_API)와 통합됩니다. 사이트가 `Content-Security-Policy: require-trusted-types-for 'script'`로 Trusted Types를 강제하면, 브라우저는 `innerHTML` 같은 주입 지점<sup>Injection Sink</sup>에 전달되는 값이 일반 문자열이 아니라 정제 정책을 통해 만든 타입 객체(`TrustedHTML`, `TrustedScript`, `TrustedScriptURL`)이기를 요구합니다.

이전에는 React가 DOM API에 값을 전달하기 전에 항상 (`'' + value`로) 문자열로 변환했기 때문에, Trusted Types 객체가 브라우저가 거부하는 일반 문자열로 되돌아갔습니다. 이제 React는 이런 값을 변환 없이 그대로 전달하므로 브라우저가 값을 검증할 수 있고 Trusted Types 정책이 의도대로 동작합니다.

---

## 새로운 React 서버 컴포넌트 기능 {/*new-react-server-components-features*/}

### 서버 컴포넌트에서 `<Context>`를 직접 렌더링할 수 있습니다 {/*context-can-be-rendered-directly-in-server-components*/}

서버 컴포넌트는 Context를 _생성_할 수는 없지만, `'use client'` 모듈에서 불러와 _렌더링_할 수는 있습니다.

이전에는 이를 위해 클라이언트 모듈이 흔히 Provider라고 부르는 별도의 래퍼 컴포넌트를 내보내야 했습니다.

```js {7-9}
// user-context.js
'use client';
import { createContext } from 'react';

export const UserContext = createContext(null);

export function UserProvider({ currentUser, children }) {
  return <UserContext value={currentUser}>{children}</UserContext>;
}
```

```js {8}
// server-component.js
import { UserProvider } from './user-context';

export async function Layout({ children }) {
  const currentUser = await getCurrentUser();

  return (
    <UserProvider currentUser={currentUser}>
      {children}
    </UserProvider>
  )
}
```

이 예시에서 Provider는 서버 컴포넌트에서 받은 Prop을 Context에 그대로 전달하는 것 외에는 아무것도 하지 않습니다.

React 19.3에서는 서버 컴포넌트가 추가 래퍼 컴포넌트 없이 `'use client'` 모듈에서 Context를 불러와 직접 렌더링할 수 있습니다.

```js {5}
// user-context.js
'use client';
import { createContext } from 'react';

export const UserContext = createContext(null);
```

```js {8}
// server-component.js
import { UserContext } from './user-context';

export async function Layout({ children }) {
  const currentUser = await getCurrentUser();

  return (
    <UserContext value={currentUser}>
      {children}
    </UserContext>
  )
}
```

이 기능은 서버 컴포넌트가 클라이언트 트리의 나머지 부분과 데이터를 공유하기 위해서만 존재하는 Context에 특히 유용합니다.


---

## 변경 로그 {/*changelog*/}

기타 주목할 만한 변경 사항
- `react`: Transition을 하나의 렌더링으로 묶지 않고 독립적으로 렌더링하여, 느린 Transition이 관련 없는 Transition을 더 이상 지연시키지 않음 [#37290](https://github.com/react/react/pull/37290)
- `react-dom`: 클라이언트에서 렌더링된 루트와 동일하게 Hydration 중에도 Strict Mode에서 Effect를 두 번 실행 [#35961](https://github.com/react/react/pull/35961)
- `react`: 조건문에서 `use`를 잘못 사용하면 경고 추가 [#37104](https://github.com/react/react/pull/37104)
- `react`: `useActionState` 오류 메시지의 "form state"를 "action state"로 변경 [#35790](https://github.com/react/react/pull/35790)
- `react-dom`: `onFullscreenChange`와 `onFullscreenError` 이벤트 지원 추가 [#34621](https://github.com/react/react/pull/34621)
- `react-dom`: `maskType` SVG 프로퍼티 지원 추가 [#35921](https://github.com/react/react/pull/35921)
- `react-dom`: 모듈 리소스에 `fetchPriority` 지원 [#36835](https://github.com/react/react/pull/36835)
- `react-dom`: Server Action 후 React가 폼을 자동으로 초기화할 때 `onReset` 실행 [#35176](https://github.com/react/react/pull/35176)
- `react-dom`: `submit` 이벤트에 `submitter` 포함 [#35590](https://github.com/react/react/pull/35590)
- `react-dom`: iframe의 `credentialless`를 불리언 어트리뷰트로 인식 [#36148](https://github.com/react/react/pull/36148)
- `react-dom`: `resize` 이벤트로 인한 업데이트를 다음 프레임까지 일괄 처리 [#35117](https://github.com/react/react/pull/35117)
- `react-server`: `Error.cause` [#35810](https://github.com/react/react/pull/35810)와 `AggregateError.errors` [#36156](https://github.com/react/react/pull/36156)를 클라이언트로 전송
- `react-server`: Flight에서 `<Activity>` 지원 추가 [#34697](https://github.com/react/react/pull/34697)

주목할 만한 버그 수정

- `react`: `useDeferredValue`가 이전 값에 머무는 문제 수정 [#36134](https://github.com/react/react/pull/36134)
- `react`: Suspense Fallback으로의 Context 전파 [#36160](https://github.com/react/react/pull/36160) 및 지연된 Suspense 경계를 통한 Context 전파 [#35839](https://github.com/react/react/pull/35839) 수정
- `react`: 숨겨진 트리 안의 Dehydrated Suspense 경계를 업데이트할 때 멈추는 문제 수정 [#37135](https://github.com/react/react/pull/37135)
- `react`: `<Activity>` 트리가 숨겨져 있는 동안 일어난 스토어 변경을 `useSyncExternalStore`가 놓치는 문제 수정 [#36947](https://github.com/react/react/pull/36947)
- `react`: `forwardRef`와 `memo` 컴포넌트에서 `useEffectEvent`가 최신 값을 읽도록 수정 [#34831](https://github.com/react/react/pull/34831)
- `react`: 컴포넌트 State가 업데이트될 때 폼 상태가 초기화되는 문제 수정 [#34075](https://github.com/react/react/pull/34075)
- `react`: `lazy`, `memo`, 컴포넌트 종류를 바꾸는 수정과 관련된 여러 Fast Refresh 버그 수정 [#36965](https://github.com/react/react/pull/36965), [#36964](https://github.com/react/react/pull/36964), [#36963](https://github.com/react/react/pull/36963), [#36950](https://github.com/react/react/pull/36950)
- `react`: `<title>`을 포함한 `<Activity>`의 모드가 `visible`에서 `hidden`으로 바뀐 뒤에도 `<title>`이 `<head>`로 호이스팅되던 버그 수정 [#34983](https://github.com/react/react/pull/34983)
- `react`: 숨겨진 `<Activity>` 밖으로 오류가 빠져나가지 않도록 수정 [#35074](https://github.com/react/react/pull/35074)
- `react`: 숨겨진 `<Activity>` 안에서 렌더링된 포털 콘텐츠 숨김 [#35091](https://github.com/react/react/pull/35091)
- `react`: 오류 메시지에서 내부 `<Offscreen>` 타입을 언급하지 않도록 수정 [#35763](https://github.com/react/react/pull/35763)
- `react-dom`: 포커스가 위임된 엘리먼트와 이미 포커스된 엘리먼트의 포커스 처리 수정 [#36010](https://github.com/react/react/pull/36010)
- `react-dom`: DOM 명세에 따라 캡처 옵션을 정규화하여 `FragmentInstance` 리스너 누수 수정 [#36047](https://github.com/react/react/pull/36047)
- `react-dom`: 모바일 Safari에서 `<ViewTransition>`이 충돌하는 문제 수정 [#35337](https://github.com/react/react/pull/35337)
- `react-dom`: `SuspenseList`와 함께 사용할 때 `<ViewTransition>`이 충돌하는 문제 수정 [#35520](https://github.com/react/react/pull/35520)
- `react-dom`: `type="number"` 입력의 `defaultValue`를 다른 입력 타입과 일치하도록 업데이트 [#36980](https://github.com/react/react/pull/36980)
- `react-dom`: `innerHTML`이 바뀌지 않았으면 설정하지 않도록 수정 [#36949](https://github.com/react/react/pull/36949)
- `react-dom`: `nonce` 어트리뷰트에서 Hydration 불일치가 잘못 감지되는 문제 수정 [#37030](https://github.com/react/react/pull/37030)
- `react-dom`: Deno에서 `react-dom/server`가 멈추는 문제 수정 [#35235](https://github.com/react/react/pull/35235)
- `react-server`: `decodeReplyFromBusboy`에서 `FormData` 항목이 누락되는 문제 수정 [#36468](https://github.com/react/react/pull/36468)
- `react-server`: 깊은 비동기 체인에서 발생하는 스택 오버플로 [#35612](https://github.com/react/react/pull/35612)와 디버그 정보가 기하급수적으로 늘어나 발생하는 `RangeError` [#37481](https://github.com/react/react/pull/37481) 수정

전체 변경 사항은 [변경 로그](https://github.com/react/react/blob/main/CHANGELOG.md)를 참고하세요.

---

_이 글을 작성해주신 [Sam Selikoff](https://x.com/samselikoff), 그리고 이 글을 검토해주신 [Matt Carroll](https://mattcarrollcode.com/), [Dan Abramov](https://bsky.app/profile/danabra.mov), [Andrew Clark](https://x.com/acdlite)에게 감사드립니다._
