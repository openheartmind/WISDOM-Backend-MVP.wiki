Every Nest application has at least one module—the root module—which serves as the starting point for Nest to build the application graph.

A module is a class annotated with the @Module() decorator. This decorator provides metadata that Nest uses to organize and manage the application structure efficiently.

![](https://docs.nestjs.com/assets/Modules_1.png)

So basically lets say we are making a authentication module. We start by creating a `auth.module.ts` (In nestjs , you add the type of file you are creating in the name of the file like `*.module.ts` .
Inside `auth.module.ts` you have 

```
@Module({
  imports: [DatabaseModule, SupabaseModule],
  controllers: [AuthController],
  providers: [AuthService],
  exports: [AuthService],
})
export class AuthModule {}
```
So `imports` is where you specify other imports from other application or node modules. 

## Providers
The key idea behind a provider is that it can be injected as a dependency, allowing objects to form various relationships with each other. The responsibility of "wiring up" these objects is largely handled by the Nest runtime system. Sometimes we call it a service i.e in our case `auth.service.ts`. Now if you want to export a business logic in a service or provider , you need to specify in `exports` in `auth.module.ts`
which can now be injected in any other module.  You can learn more here https://docs.nestjs.com/modules.

auth.service.ts file:

```
@Injectable()
export class AuthService {
  constructor(
    private supabaseService: SupabaseService,
    private databaseService: DatabaseService,
  ) { }
}
```

## Controllers
Controllers are responsible for handling incoming requests and sending responses back to the client. Basically its the logic which routes the HTTP connections to the business logic in the providers or services

```
@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) { }
}
```



 