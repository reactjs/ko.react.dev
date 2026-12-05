---
title: 에이전트를 위한 React DevTools
version: experimental
---

<Experimental>

**`react-devtools-cdt-mcp`는 실험적 기능입니다.** [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)의 [실험적인 서드 파티 개발자 도구 API](https://developer.chrome.com/blog/devtools-for-agents-3p-tools)를 기반으로 만들어졌으며, 도구와 그 출력은 릴리스마다 바뀔 수 있습니다.

</Experimental>

<Intro>

`react-devtools-cdt-mcp`는 React DevTools가 개발자에게 보여주는 앱의 모습을 AI 코딩 에이전트에게도 똑같이 보여줍니다. 컴포넌트 트리, Props, Hook, Owner, 소스 위치, 렌더링 시간을 볼 수 있습니다.

```js
import 'react-devtools-cdt-mcp/register';
```

</Intro>

<InlineToc />

---

## 개요 {/*overview*/}

[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)로 브라우저를 조작하는 코딩 에이전트는 클릭하고, 스냅숏을 찍고, DOM을 읽을 수 있습니다. 하지만 DOM만으로는 어떤 컴포넌트가 버튼을 렌더링했는지, 어떤 State를 가지고 있는지, 상호작용이 왜 느렸는지 알 수 없습니다.

`react-devtools-cdt-mcp`는 디버깅하려는 페이지에 불러오는 작은 브라우저 라이브러리입니다. 이 라이브러리는 페이지에 React 도구 그룹을 등록합니다. Chrome DevTools MCP가 해당 페이지에 연결되면 도구를 자동으로 찾아내고, 에이전트는 다른 MCP 도구처럼 이 도구를 호출할 수 있습니다.

<Note>

`react-devtools-cdt-mcp`는 MCP 서버가 **아니며**, MCP 클라이언트 설정에 추가하지 않습니다. 페이지 안에서 실행됩니다. 설정해야 하는 MCP 서버는 Chrome DevTools MCP 하나뿐입니다.

</Note>

---

## 설정 {/*setup*/}

#### 패키지 설치하기 {/*install-the-package*/}

<TerminalBlock>

npm install --save-dev react-devtools-cdt-mcp

</TerminalBlock>

#### React보다 먼저 불러오기 {/*import-it-before-react*/}

앱의 진입 파일 맨 위, 즉 어떤 코드보다도 `react-dom`을 불러오기 **전에** `register` 진입점을 불러오세요.

```js {1}
import 'react-devtools-cdt-mcp/register';

import { createRoot } from 'react-dom/client';
import App from './App';

createRoot(document.getElementById('root')).render(<App />);
```

`react-devtools-cdt-mcp`는 React보다 먼저 로드되어야 합니다. React 다음에 불러오면 도구가 컴포넌트를 찾지 못합니다.

<Pitfall>

`react-devtools-cdt-mcp`는 React DevTools 확장 프로그램과 같은 방식으로 React에 연결되며, React가 모든 커밋을 자신에게 보고하도록 합니다. 이 때문에 앱이 느려지므로 개발 빌드에만 포함하세요.

</Pitfall>

#### Chrome DevTools MCP 설정하기 {/*set-up-chrome-devtools-mcp*/}

에이전트에는 [서드 파티 개발자 도구](https://developer.chrome.com/blog/devtools-for-agents-3p-tools)가 활성화된 [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)가 필요합니다. [Chrome DevTools MCP 문서](https://github.com/ChromeDevTools/chrome-devtools-mcp#getting-started)를 따라 설정하세요. 에이전트가 `react-devtools-cdt-mcp/register`를 불러오는 페이지를 열면 React 도구 목록을 확인하고 호출할 수 있습니다.

---

## 직접 해보기 {/*try-it*/}

도구가 무엇을 반환하는지 보는 데 에이전트가 꼭 필요하지는 않습니다. 아래 샌드박스는 앱에서와 똑같이 `react-devtools-cdt-mcp/register`를 불러오고, 앱 아래에 작은 **도구 콘솔**을 추가합니다. 이 콘솔은 Chrome DevTools MCP와 같은 방식, 즉 `devtoolstooldiscovery` 이벤트를 디스패치하는 방식으로 React 도구를 찾아내고 직접 호출할 수 있게 해줍니다.

도구를 고르고 JSON 매개변수를 수정한 다음 **Run tool**을 누르세요. 에이전트 역할을 맡아 따라 해볼 수 있는 디버깅 과정은 다음과 같습니다.

1. **컴포넌트 찾기.** `{"name": "Row"}`로 `react_find_components`를 실행하세요. 각 결과에는 `"r12"` 같은 `uid`가 있으며, 다른 도구에서도 이 값을 사용할 수 있습니다.
2. **살펴보기.** 그중 하나의 uid와 `"includeHooks": true`로 `react_get_component_by_uid`를 실행해 Props와 Hook을 확인하세요.
3. **화면에서 시작하기.** `react_get_component_by_dom_element`를 선택하고 **Pick element**를 누른 다음, 목록에서 상품 하나를 클릭해 그 상품을 렌더링한 호스트 컴포넌트를 가져오세요.
4. **상호작용 프로파일링하기.** `react_start_profiling`을 실행하고 앱에서 **Add to cart**를 클릭한 다음 `react_stop_profiling`을 실행하세요.
5. **렌더링된 것 확인하기.** `react_get_trace_overview`를 실행한 다음 커밋 `0`에 대해 `react_get_commit_report`를 실행해 해당 커밋에서 어떤 컴포넌트가 렌더링되었고 각각 얼마나 걸렸는지 확인하세요.

<Sandpack>

```js src/App.js active
import { useState } from 'react';

const PRODUCTS = Array.from({ length: 20 }, (_, i) => ({
  id: i,
  name: 'Product ' + (i + 1),
  price: 10 + i,
}));

export default function App() {
  const [query, setQuery] = useState('');
  const visibleProducts = PRODUCTS.filter((product) =>
    product.name.toLowerCase().includes(query.toLowerCase())
  );
  return (
    <main>
      <Cart />
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Filter products"
      />
      <ProductList products={visibleProducts} />
    </main>
  );
}

function Cart() {
  const [count, setCount] = useState(0);
  return (
    <header>
      <CartBadge count={count} />
      <button onClick={() => setCount((c) => c + 1)}>Add to cart</button>
    </header>
  );
}

function CartBadge({ count }) {
  return <span className="badge">Cart: {count}</span>;
}

function ProductList({ products }) {
  return (
    <ul>
      {products.map((product) => (
        <ProductRow key={product.id} product={product} />
      ))}
    </ul>
  );
}

function ProductRow({ product }) {
  return (
    <li>
      {product.name} <b>${product.price}</b>
    </li>
  );
}
```

```js src/index.js
import 'react-devtools-cdt-mcp/register';

import { createRoot } from 'react-dom/client';
import './styles.css';
import App from './App';
import { mountToolConsole } from './ToolConsole';

createRoot(document.getElementById('root')).render(<App />);
mountToolConsole();
```

```js src/ToolConsole.js hidden
// A tiny stand-in for chrome-devtools-mcp. It discovers the React tool group
// the same way chrome-devtools-mcp does (the `devtoolstooldiscovery` event)
// and lets you call the tools by hand.
function discoverToolGroup() {
  let toolGroup = null;
  const event = new Event('devtoolstooldiscovery');
  event.respondWith = group => {
    toolGroup = group;
  };
  window.dispatchEvent(event);
  return toolGroup;
}

function firstUid(tools, name) {
  const find = tools.find(t => t.name === 'react_find_components');
  const result = find.execute({name});
  return result.results && result.results[0] ? result.results[0].uid : 'r0';
}

function exampleParams(tools, toolName) {
  switch (toolName) {
    case 'react_get_component_tree':
      return {depth: 4};
    case 'react_find_components':
      return {name: 'Row'};
    case 'react_get_component_by_uid':
      return {uid: firstUid(tools, 'App'), includeHooks: true};
    case 'react_get_component_by_dom_element':
      return {element: '(click "Pick element", then click the page)'};
    case 'react_get_component_source':
    case 'react_get_owner_stack_trace':
    case 'react_get_parent_stack':
    case 'react_get_owner_stack':
      return {uid: firstUid(tools, 'CartBadge')};
    case 'react_start_profiling':
      return {traceName: 'add-to-cart'};
    case 'react_stop_profiling':
      return {};
    case 'react_get_trace_overview':
      return {traceName: 'add-to-cart'};
    case 'react_get_commit_report':
      return {traceName: 'add-to-cart', commitIndex: 0};
    default:
      return {};
  }
}

export function mountToolConsole() {
  const toolGroup = discoverToolGroup();
  const container = document.createElement('section');
  container.className = 'tool-console';
  document.body.appendChild(container);
  if (toolGroup === null) {
    container.textContent =
      'No tools found. Import react-devtools-cdt-mcp/register before React.';
    return;
  }
  const {tools} = toolGroup;
  container.innerHTML = `
    <h3>Tool console</h3>
    <select></select>
    <p class="description"></p>
    <textarea rows="3" spellcheck="false"></textarea>
    <div class="actions">
      <button class="run">Run tool</button>
      <button class="pick" hidden>Pick element</button>
    </div>
    <pre class="output"></pre>
  `;
  const select = container.querySelector('select');
  const description = container.querySelector('.description');
  const textarea = container.querySelector('textarea');
  const runButton = container.querySelector('.run');
  const pickButton = container.querySelector('.pick');
  const output = container.querySelector('pre');
  let pickedElement = null;

  for (const tool of tools) {
    const option = document.createElement('option');
    option.value = tool.name;
    option.textContent = tool.name;
    select.appendChild(option);
  }

  function selectTool() {
    const tool = tools.find(t => t.name === select.value);
    description.textContent = tool.description;
    textarea.value = JSON.stringify(exampleParams(tools, tool.name));
    pickButton.hidden = tool.name !== 'react_get_component_by_dom_element';
    pickedElement = null;
  }

  function run() {
    const tool = tools.find(t => t.name === select.value);
    let params;
    try {
      params = JSON.parse(textarea.value || '{}');
    } catch (error) {
      output.textContent = 'Invalid JSON: ' + error.message;
      return;
    }
    if (tool.name === 'react_get_component_by_dom_element') {
      params.element = pickedElement;
    }
    const result = tool.execute(params);
    output.textContent = JSON.stringify(result, null, 2);
  }

  pickButton.addEventListener('click', () => {
    output.textContent = 'Click any element in the app above...';
    document.addEventListener(
      'click',
      event => {
        if (container.contains(event.target)) {
          return;
        }
        event.preventDefault();
        event.stopPropagation();
        pickedElement = event.target;
        textarea.value = JSON.stringify({
          element: '<' + event.target.tagName.toLowerCase() + '>',
        });
        run();
      },
      {capture: true, once: true},
    );
  });
  select.addEventListener('change', selectTool);
  runButton.addEventListener('click', run);
  selectTool();
}
```

```css src/styles.css hidden
header { display: flex; gap: 8px; align-items: center; margin-bottom: 8px; }
.badge { padding: 2px 8px; border-radius: 10px; background: #087ea4; color: white; }
ul { padding-left: 20px; max-height: 160px; overflow: auto; }
.tool-console { margin-top: 20px; padding-top: 12px; border-top: 1px solid #ddd; }
.tool-console select, .tool-console textarea { width: 100%; font-family: monospace; }
.tool-console .actions { display: flex; gap: 8px; margin: 8px 0; }
.tool-console pre { background: #f6f7f9; padding: 8px; max-height: 300px; overflow: auto; }
```

```json package.json hidden
{
  "dependencies": {
    "react": "latest",
    "react-dom": "latest",
    "react-scripts": "latest",
    "react-devtools-cdt-mcp": "0.0.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject"
  }
}
```

</Sandpack>

<Note>

이 샌드박스의 도구 콘솔은 이 페이지에서 도구를 직접 써볼 수 있도록 Chrome DevTools MCP를 대신합니다. 실제 앱에서는 이런 코드를 작성할 필요가 없습니다. Chrome DevTools MCP가 도구를 찾아내고, 어떤 도구를 호출할지는 에이전트가 결정합니다.

</Note>

---

## 레퍼런스 {/*reference*/}

### 도구 {/*tools*/}

`react-devtools-cdt-mcp`는 `react`라는 도구 그룹을 등록합니다. 에이전트는 Chrome DevTools MCP를 통해 이 도구를 호출합니다.

* `react_get_component_tree`: 컴포넌트 트리의 스냅숏을 반환합니다.
* `react_find_components`: 이름으로 컴포넌트를 찾습니다.
* `react_get_component_by_uid`: 컴포넌트의 Props와 Hook을 반환합니다.
* `react_get_component_by_dom_element`: DOM 엘리먼트에 해당하는 React 호스트 컴포넌트를 반환합니다.
* `react_get_parent_stack`: 컴포넌트가 트리의 어디에 마운트되어 있는지 반환합니다.
* `react_get_owner_stack`: JSX에서 해당 컴포넌트를 만든 컴포넌트들을 반환합니다.
* `react_get_owner_stack_trace`: 컴포넌트의 Owner 스택을 스택 트레이스 형태로 반환합니다.
* `react_get_component_source`: 컴포넌트가 정의된 위치를 반환합니다.
* `react_start_profiling`: 렌더링 시간 기록을 시작합니다.
* `react_stop_profiling`: 렌더링 시간 기록을 멈춥니다.
* `react_get_trace_overview`: 기록에 포함된 모든 커밋의 요약을 반환합니다.
* `react_get_commit_report`: 커밋에서 어떤 컴포넌트가 렌더링되었고 각각 얼마나 걸렸는지 반환합니다.

컴포넌트는 `"r5"` 같은 짧고 안정적인 uid로 식별됩니다. uid는 모든 도구와 리렌더링에 걸쳐 유지되지만, 페이지를 새로 고치면 바뀝니다.

모든 도구는 직렬화 가능한 일반 객체를 반환합니다. 도구가 실패하면 대신 `error` 메시지가 담긴 객체를 반환합니다.

---

### `register(target?)` {/*register*/}

`react-devtools-cdt-mcp/register`를 불러오는 대신 직접 `register`를 호출해 React DevTools Hook을 설치하고 Chrome DevTools MCP에 React 도구를 등록할 수 있습니다.

```js
import { register } from 'react-devtools-cdt-mcp';

register();
```

#### 매개변수 {/*register-parameters*/}

* **선택 사항** `target`: Hook을 설치할 전역 객체입니다. 기본값은 `globalThis`입니다.

#### 반환값 {/*register-returns*/}

`register`는 두 개의 프로퍼티를 가진 객체를 반환합니다.

* `facade`: 설치된 React DevTools Hook과 도구가 읽는 상태입니다.
* `unregister`: Chrome DevTools MCP에 React 도구를 등록하는 것을 멈추는 함수입니다.

#### 주의 사항 {/*register-caveats*/}

* React가 초기화되기 전에 `register`를 호출하세요. 그렇지 않으면 React가 Hook에 연결되지 않습니다.
* 같은 `target`에 대해 `register`를 다시 호출하면 기존 등록을 반환합니다.

---

## 문제 해결 {/*troubleshooting*/}

#### 에이전트가 React 도구를 찾지 못합니다 {/*my-agent-doesnt-see-any-react-tools*/}

Chrome DevTools MCP 설정에서 [서드 파티 개발자 도구](https://developer.chrome.com/blog/devtools-for-agents-3p-tools)가 활성화되어 있는지 확인하세요. 그다음 Chrome DevTools MCP에서 선택한 페이지가 `react-devtools-cdt-mcp/register`를 불러오는지 확인하세요. 도구는 페이지가 로드되거나 선택될 때 페이지별로 탐색됩니다.

#### 컴포넌트 트리가 비어 있습니다 {/*the-component-tree-is-empty*/}

React가 초기화된 후에 `react-devtools-cdt-mcp/register`를 불러온 경우입니다. `react-dom`을 불러오는 어떤 import보다도 앞서도록 진입 파일의 맨 첫 줄로 import를 옮기세요.

#### 브라우저와 유사한 환경에 관한 오류가 발생합니다 {/*im-getting-an-error-about-a-browser-like-environment*/}

`react-devtools-cdt-mcp/register`는 서버 렌더링 중이나 테스트처럼 브라우저 밖에서 불러오면 오류를 던집니다. 클라이언트 측 코드에서만 불러오거나, 안전한 곳에서 패키지 루트의 `register()`를 직접 호출하세요.

#### 소스 위치와 Owner 스택이 비어 있습니다 {/*source-locations-and-owner-stacks-are-empty*/}

이 데이터는 React의 개발 빌드에만 존재합니다. 프로덕션 빌드가 아닌 앱의 개발 서버를 실행하고 있는지 확인하세요.

#### uid가 더 이상 동작하지 않습니다 {/*a-uid-stopped-working*/}

uid는 페이지를 새로 고치면 유지되지 않습니다. 새로 고친 후에는 `react_get_component_tree`나 `react_find_components`로 새 uid를 가져오세요.
