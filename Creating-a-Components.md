# Creating a components

You have to remember a few things during composing a components. First at all, you are using a React library for creating a components. You should not implement any logic behind the components. Just keep in mind the component is a simple element with behaviour and simple styling (like HTML input element).
And DO NOT use a component state. If you thing you really know what are you doing and this is only for component bevaviour, you'd probably wrong. If you are not sure for 101%, just use redux state for it.
Why? because it is hard to debug and finding a potential bugs when you are using a component state.

> for mor information go to [react-doc](https://facebook.github.io/react/docs/components-and-props.html)

example of usage.

```js
import React from 'react';
import PropTypes from 'prop-types';
import styles from './Button.css';

export default class Button extends React.Component {
  static propTypes = {
    onClick: PropTypes.func,
    children: PropTypes.string,
  }

  render() {
    const {
      onClick,
      children,
    } = this.props;

    return (
      <div>
        <button className={styles.container} onClick={onClick}> { children } </button>
      </div>
    );
  }
}
```

If you want to use component `Button` just import it `import Button from 'components/Button/Button';`
and use like below
```js
<Button onClick={ func() }> Click me </Button>
```