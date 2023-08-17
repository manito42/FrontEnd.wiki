# Storybook / Chromatic 설정

### 더 편하게 볼 수 있는 노션링크
- [Click](https://www.notion.so/chloekkk/Storybook-Chromatic-70ef8bd3bd0f418db6d469cd45411c7d?pvs=4)

# 📚 What is Storybook?


`Storybook` 라이브러리는 `UI` 컴포넌트 랜더링을 캡쳐하여 편하게 미리보기 기능을 제공하는 라이브러리이다. 스토리북을 통해서 개발자는 여러 시나리오에 따른 컴포넌트 랜더링을 실험해볼 수 있다. 

## Install


1. install storybook
    
    ```bash
    npx storybook@next init
    ```
    
    - 📦 Install the required dependencies.
    - 🛠 Setup the necessary scripts to run and build Storybook.
    - 🛠 Add the default Storybook configuration.
    - 📝 Add some boilerplate stories to get you started.
    - 📡 Set up telemetry to help us improve Storybook. Read more about it [here](https://storybook.js.org/docs/react/configure/telemetry).
    
2. migration 하기 
    
    ```bash
    npx storybook@next automigrate
    ```
    
    - `github-flavored-markdown-mdx`
    - `eslintPlugin`
    

[Install Storybook](https://storybook.js.org/docs/react/get-started/install/)

## P**rerequisite**


- 각 컴포넌트에 대해 스토리 컴포넌트를 만드려면 `.stories.js` or `.stories.ts` 의 확장자의 파일을 만들어 주어야 한다.
- 각 컴포넌트에 대한 타입스크립트 설정을 위해 `StoryObj<Component>` 타입을 추가해주어야 한다.
    - 그래야지 스토리북 컴포넌트가 컴포넌트 내부의 속성들에 대한 타입을 알 수 있다.
- 스토리 컴포넌트는 최종적으로 `render` 키 속성에 함수를 정의해주어 렌더링 된다.

- **example of Button.stories.tsx**
    
    ```tsx
    import type { Meta, StoryObj } from '@storybook/react';
    
    import { Button } from './Button';
    
    const meta: Meta<typeof Button> = {
      /* 👇 The title prop is optional.
       * See https://storybook.js.org/docs/7.0/react/configure/overview#configure-story-loading
       * to learn how to generate automatic titles
       */
      title: 'Button',
      component: Button,
    };
    
    export default meta;
    type Story = StoryObj<typeof Button>;
    
    /*
     *👇 Render functions are a framework specific feature to allow you control on how the component renders.
     * See https://storybook.js.org/docs/7.0/react/api/csf
     * to learn how to use render functions.
     */
    export const Primary: Story = {
      render: () => <Button primary label="Button" />,
    };
    ```
    

## Configuration


`Storybook` 은 다운로드 받았을 때, default configuration 을 준다. 그러나 사용자가 원하면 원하는 방식으로 설정을 할 수 있다. 

아래는 스토리북의 default configuration 이다. 

```tsx
import type { StorybookConfig } from '@storybook/react-vite';
const config: StorybookConfig = {
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|ts|tsx)'],
  addons: ['@storybook/addon-links', '@storybook/addon-essentials', '@storybook/addon-interactions', '@storybook/addon-mdx-gfm'],
  framework: {
    name: '@storybook/react-vite',
    options: {}
  },
  docs: {
    autodocs: 'tag'
  }
};
export default config;
```

- `stories` : 스토리북 파일의 위치
- `staticDir` : 정적 파일을 담고 있는 디렉토리
- `addons` : 스토리북의 addons plugins
- `framework` : 스토리북은 특정 환경에 따른 환경 설정을 할 수 있음 (우리 같은 경우 vite)
- `env` : 스토리북 커스텀 환경변수 설정
- more options ➡️ [https://storybook.js.org/docs/react/configure/overview](https://storybook.js.org/docs/react/configure/overview)

### Storybook with 💅🏻 styled-component

 CSS-in-JS 의 styled-component 라이브러리와 스토리북을 사용하기 위한 설정. 우리 프로젝트 같은 경우는 `GlobalStyle` 이 있는데 모든 스토리 컴포넌트에 `GlobalStyle` 과 `theme` 을 설정해주어야 했다. 

1. storybook styling plugin 설치
    
    ```tsx
    yarn add -D @storybook/addon-styling
    ```
    

1. `.storybook/main.js` 에 추가
    
    ```tsx
    module.exports = {
      stories: ['../stories/**/*.stories.mdx', '../stories/**/*.stories.@(js|jsx|ts|tsx)'],
      addons: ['@storybook/addon-essentials', '@storybook/addon-styling'],
    };
    ```
    

[Integrate Styled Components with Storybook | Storybook](https://storybook.js.org/recipes/styled-components)

### Global Rendering Configuring

- **decorators**
    - 모든 스토리에 설정되는 데코레이터
- **parameters**
    - 모든 스토리에 설정되는 파라미터
- **globalTypes**
    - `toolbar` 메뉴에 적용되는 글로벌 타입

[Configure Storybook](https://storybook.js.org/docs/react/configure/overview#configure-story-loading)

## Control Pannel

![Untitled](Storybook%20Chromatic%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2070ef8bd3bd0f418db6d469cd45411c7d/Untitled.png)

`Control Panel` 은 하단의 컴포넌트의 `property` 를 조절할 수 있는 패널을 가리킨다. 스토리북의 `argTypes` 와 `parameters` 로 컨트롤 패널을 입맛에 맞게 설정해줄 수 있다. 

### ArgTypes

```tsx
const meta = {
  title: 'Layout/Header',
  component: Header,
  argTypes: {
    variant: {
      options: ['primary', 'secondary'],
      control: { type: 'radio' },
    },
  },
} satisfies Meta<typeof Component>;
```

- `propName` : 컴포넌트 프로퍼티의 이름 (ex. variant)
    - `options` : 컴포넌트 프로퍼티의 값
    - `control` : 컨트롤 타입

[Controls](https://storybook.js.org/docs/react/essentials/controls)

### Parameters

---

```tsx
const meta = {
  title: 'Layout/Header',
  component: Header,
  parameters: {
    layout: 'fullscreen' | 'centered' | 'padded';
  },
} satisfies Meta<typeof Component>;
```

- `centered`: center the component horizontally and vertically in the Canvas
- `fullscreen`: allow the component to expand to the full width and height of the Canvas
- `padded`: ***(default)*** Add extra padding around the component

[Story layout](https://storybook.js.org/docs/react/configure/story-layout)

## Storybook with VSCode

---

`Storybook` 을 사용할 때, 각 컴포넌트에 대한 반복적인 코드를 작성해주어야 하는데 이 부분이 귀찮아서 내가 쓰는 방식대로 `vscode snippet` 을 만들었다.

아래의 코드를

<aside>
📁  `Ctrl + Shift + P` > `Snippet` 검색 > `Configure User Snippets` > `typescript.json`

</aside>

에 추가하면 스토리 파일을 만들기 전에 `story` 만 쳐도 대부분 완성되는 것을 확인 할 수 있다 ^_^ 

```tsx
{
  "story": {
    "prefix": "story",
    "body": [
      "import type { StoryObj } from '@storybook/react';",
      "import { $1 } from './$1';",
      "",
      "const meta = {",
      "  title: 'Common/$1',",
      "  component: $1,",
      "  argTypes: {},",
      "  parameters: {},",
      "  decorators: [],",
      "};",
      "",
      "export default meta;",
      "type Story = StoryObj<typeof meta>;",
      "",
      "export const Default: Story = {",
      "  args: {},",
      "};",
      ""
    ]
  }
}
```

## Storybook with react-router

[React Router v6 Addon | Storybook: Frontend workshop for UI development](https://storybook.js.org/addons/storybook-addon-react-router-v6)


# What is Chromatic?


![Untitled](Storybook%20Chromatic%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%2070ef8bd3bd0f418db6d469cd45411c7d/Untitled%201.png)

`Chromatic` 은 `Storybook` 을 사용할 때 클라우드 기반으로 지속적 배포를 하여 협업을 원활하게 해주는 툴이다. 

[Introduction • Chromatic docs](https://www.chromatic.com/docs/)

## Install


1. install chromatic
    
    ```tsx
    yarn add -D chromatic
    ```
    
2. 스토리북 배포하기
    
    ```tsx
    npx chromatic --project-token=<token>
    ```
    
    토큰 값을 넣어주기만 해도 완성! ㅎㅎ
    

## Github Action CI 설정


이제 `Chormatic` 을 설치했으니, 클라우드 환경에서 공유할 수 있는 `CI` 만 설치하면 된다. 

먼저, 우리 프로젝트에서의 `chormatic-CI` 코드는 다음과 같다. 

기본적인 `CI` 코드는 [**공식홈페이지**](https://www.chromatic.com/docs/github-actions)에 있는 코드를 따랐다.

- `on` : 이벤트는 PR 이 올라오면 돌아가는 방식으로 하였고, PR 내부에 `**.stories.ts,tsx` 코드가 올라올때문 돌아가게 설정해놓았다.
- `steps` : 스텝의 **Install dependencies** 와 **Publish to Chromatic** 은 홈페이지에 있는 코드를 그대로 따랐다. 추가적으로 **Publish Summary** 를 따로 두었는데, 이 부분은 `Chormatic` 에 올라간 컴포넌트 수와 링크를 표로 간략하게 표시해준다.
- `secrets.TOKEN` : 시크릿 토큰은 깃헙 셋팅에서 따로 설정해주어야 한다.

```yaml
# .github/workflows/chromatic.yml

# Workflow name
name: 'Chromatic'

# Event for the workflow
on:
  pull_request:
    branches: [ main ]
    paths: [ '**.stories.ts', '**.stories.tsx' ]

# List of jobs
jobs:
  chromatic-deployment:
    # Operating System
    runs-on: ubuntu-latest
    # Job steps
    steps:
      - uses: actions/checkout@v1
      - name: Install dependencies
        # 👇 Install dependencies with the same package manager used in the project (replace it as needed), e.g. yarn, npm, pnpm
        run: cd frontend && yarn
        # 👇 Adds Chromatic as a step in the workflow
      - name: Publish to Chromatic
        id: chromatic
        uses: chromaui/action@v1
        # Chromatic GitHub Action options
        with:
          # 👇 Chromatic projectToken, refer to the manage page to obtain it.
          projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
          workingDir: frontend/
          # Option to prevent the workflow from failing
          exitZeroOnChanges: true
      - name: Publish Summary
        run: echo -e "| Results |  |\n| --- | --- |\n| Build Results | ${{steps.chromatic.outputs.buildUrl}} |\n| Storybook Preview | ${{steps.chromatic.outputs.storybookUrl}} |\n| Component Count | ${{steps.chromatic.outputs.componentCount}} |" >> $GITHUB_STEP_SUMMARY
```

### 결과

```yaml
짠!!!! 이제 스토리북 파일이 올라오면 아래와 같이 깃헙액션이 동작하는 것을 확인할 수 있다.
```

이게 진짜 신기한게, 아래의 `Storybook Publish` 옆에 **Details** 버튼을 누르면 배포된 링크로 연결된다~~ 짱편함 왕왕굳


