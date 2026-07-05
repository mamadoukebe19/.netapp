# .NET App on OpenShift

## Project structure
```
.net-app/
├── dotnet-app.csproj
├── Program.cs
├── Pages/
│   ├── Index.cshtml        # Beautiful landing page
│   └── Index.cshtml.cs
├── Dockerfile              # Multi-stage, non-root, port 8080
└── openshift/
    └── deployment.yaml     # Deployment + Service + Route
```

## Run locally
```bash
dotnet run
# → http://localhost:5000
```

## Build & push to OpenShift internal registry
```bash
# Login
oc login <cluster-url>
oc project <your-project>

# Build image
docker build -t dotnet-app:latest .

# Tag & push
docker tag dotnet-app:latest \
  image-registry.openshift-image-registry.svc:5000/<your-project>/dotnet-app:latest

docker push \
  image-registry.openshift-image-registry.svc:5000/<your-project>/dotnet-app:latest
```

## Deploy on OpenShift
```bash
# Replace <YOUR_PROJECT> in the YAML first, then:
oc apply -f openshift/deployment.yaml

# Get the public URL
oc get route dotnet-app
```
