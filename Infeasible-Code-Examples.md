### Infeasible Code

Infeasible code is code that is either not forward- or not backward-reachable. Infeasible code is not necessarily an error but it is a good indicator that something is wrong with the code and, e.g., in avionics, infeasible code is forbidden by current standards. 

#### Toy Examples.
We illustrate infeasible code using two toy examples:
```java
x.foo();
if (x==null) {
  y.bar();
}
```
In the example above, `y.bar();` is unreachable because in order to reach the conditional choice `if (x==null)` the pointer `x` must point to an allocated object, otherwise the first line, `x.foo()`, would throw a `NullPointerException`.
 
```java
if (x==null) {
  y.bar();
}
x.foo();
```
In the example above, `y.bar();` is backward-unreachable because any execution of the then-branch of `if (x==null)`must throw a `NullPointerException` when executing `x.foo()`.

#### Infeasible Code in the Wild.
Here is an example of infeasible code from an open source project. In this case, the infeasible code is not a bug, but it certainly is bad style and a good indicator that the error handling can be improved. 

```java
public TaskDialog(Task task, Day day, boolean readOnly) {
  this.task = task;
  this.day = day;
  this.readOnly = readOnly;
  initComponents();
  txtDescription.setText(task.getDescription());
  txtCategory.setText(task.getKeyword());
  taNotes.setText(task.getNotes());
  cmbPriority.setSelectedIndex(task.getPriority());
  Date notificationTime = task.getNotificationTime();
  boolean notification = notificationTime != null;
  chbNotification.setSelected(notification);
  spHours.setEnabled(notification);
  lblColon.setEnabled(notification);
  spMinutes.setEnabled(notification);
  if (notification) {
    Calendar time = Calendar.getInstance();
    time.setTime(notificationTime);
    spHours.setValue(new Integer(time.get(Calendar.HOUR_OF_DAY)));
    spMinutes.setValue(new Integer(time.get(Calendar.MINUTE)));
  }
  chbAutoStart.setEnabled(notification);
  chbAutoStart.setSelected(task.automaticStart());
  boolean regular = task instanceof RegularTask;
  chbRegular.setSelected(regular);
  cmbRepetition.setEnabled(false);
  chbRegular.setEnabled(task == null); //infeasible!
  ...
```
In the last line, we have an expression `task == null`, however, this expression can never evaluate to `true` because at the beginning of the function, task is already dereferenced (`txtDescription.setText(task.getDescription());`). That is, if we reach this expression, we already have the guarantee that `task != null`.

##### Example from Tomcat
This piece of infeasible code is found in Tomcat, org.apache.tomcat.util.IntrospectionUtils line 322.
```java
if (methodParams == null)
  if (params == null || params.length == 0)
    return methods[i];
if (params == null)
  if (methodParams == null || methodParams.length == 0)
    return methods[i];
if (params.length != methodParams.length)
  continue;
```
Here, if either params or methodParams is Null, but the other one is not, we have the guarantee that the last check is reached and throws an exception. Just like any other infeasible code, this might not be a problem if the case does never occur. However, the program distinguish one case which inevitably fails if it is reachable and this is dangerous (and on top of that, we would not be able to reach full test coverage).

##### Another Example in Tomcat
Another example that was found in Tomcat and [reported](https://github.com/apache/tomcat/commit/f721cffe4f2fca61b31c000dae1f35efb6f81059).
```java
public synchronized void add(ELResolver elResolver) {
  super.add(elResolver);
 
  if (resolvers.length < size) {
    resolvers[size] = elResolver;
  } else {
    ELResolver[] nr = new ELResolver[size + 1];
    ...
```
Obviously the case where `resolvers.length < size` will cause problems.

#### Infeasible Code after Loops.
Here is a tricky example of infeasible code that can only be found using the **-loopmode 1** option:
```java
public void infeasible07(char[] temp) {
  int repos = -1;
  int end = -1;
  int j = end;
  do {
    j++;
    if (temp[j]=='a') {
      repos = j - end - 1;
    }
  } while (repos == -1 && j < temp.length);
  if (repos == -1) {
    repos=0; //unreachable
  }
}
```
The assignment `repos=0;` in the conditional choice is unreachable, but why is that? If you look at the loop, the first thing to notice is that it is a do-while loop, i.e., we always enter the loop. 
To leave the loop again, the condition `repos == -1 && j < temp.length` must be violated. That is, either `repos!=-1` (which would make our statement unreachable) or `j >= temp.length`. If we go a few lines up, we can see the conditional choice `if (temp[j]=='a')` and this can only evaluate non-exceptional if `j < temp.length`. Hence, the only way to leave the loop is if `repos!=-1` and thus the conditional choice after the loop can never evaluate to `true`.


Here is a second example of infeasible code after a loop:
```java
public void infeasible08(String source, 
    String searchString, int interncaret) {
  int temphitpoint = -1;
  boolean flaghitup = false;
  int hitUp = 0;
  do
  {
    flaghitup = false;
    temphitpoint = source.indexOf(searchString, interncaret);
    if(temphitpoint > 0 && temphitpoint < beginEndTag)
    {
      hitUp++;
      flaghitup = true;
      interncaret = temphitpoint + searchString.length();
    }
  } while(!flaghitup);
  if(hitUp == 0)
  {
    //unreachable beacuse the loop can only be left if hitUp++ is
    //executed once.
  }    
}
```
