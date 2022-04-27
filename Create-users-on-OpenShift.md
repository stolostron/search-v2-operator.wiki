- Use htpasswd to generate test users.

  ```
  htpasswd -cb ./users.htpasswd user1 pass1
  htpasswd -b ./users.htpasswd user2 pass2
  htpasswd -b ./users.htpasswd user3 pass3
  ```

- From the OCP console register the new Identity Provider and provide the `users.htpasswd` file.

- Login with the user.

- With the kubeadmin user, assign roles to the user.