* Test double - fake version of a real object used only during testing
* Types of test doubles
   * **fake** - simple working version
   * **mock** - object that records how it was used
   * **stub** - object that returns fixed values when its methods are called
   * **dummy** - object passed but never actually used
* **interface** - list functions that a class must have without saying how those functions are implemented
* Fake database implementation:

   ```
   class FakeUserDatabase : UserDatabase {

      private val users = mutableListOf<User>()

      override fun saveUsers(users: List<User>) {
         this.users.clear()
         this.users.addAll(users)
      }

      override fun getAllUsers(): List<User> {
         return users.toList()
      }

      override fun clear() {
         users.clear()
      }
   }
   ```
   * the fake stores users in memory

* Example test

   ```
   @Test
   fun syncSuccess_savesUsersToDatabase() {
      val users = listOf(User("1", "Alice"), User("2", "Bob"))

      // Inject the Fake into the Manager
      val fakeDatabase = FakeUserDatabase()
      val syncManager = UserSyncManager(TestApi(users), fakeDatabase)

      // Execute the action
      val result = syncManager.syncUsers()

      // Assert the logic
      assertTrue(result)
      assertEquals(2, fakeDatabase.getAllUsers().size)
   }
   ```
   
   * TestApi(users) is a mocked API services that alays returns the list we give it
* When to use mocks over fakes
   * when an interface has many methods and you only use one or two in a test
   * when you only care about whether a method was called, not the final state
   * when making a fake would be very complex