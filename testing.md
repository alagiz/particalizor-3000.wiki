currently, when using particalizor-3000 in your tests you'll need to add **jest-canvas-mock** to avoid canvas-related warnings:

in your src/setupTests.*
```tsx
import { configure } from "enzyme";
import Adapter from "enzyme-adapter-react-16";
import "jest-canvas-mock";

configure({ adapter: new Adapter() });
```
