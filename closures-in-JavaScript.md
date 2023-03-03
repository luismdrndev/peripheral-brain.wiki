closure is when a function/object references a variable outside of its inner scope. for example:

const a = 'dog';

const myFunc = () => {
  return a;
};

//myFunc is a closure since it uses the variable a found in the outer scope