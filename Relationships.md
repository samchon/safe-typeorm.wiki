## Belongs.ManyToOne
```typescript
import * as orm from "typeorm";
import safe from "safe-typeorm";

@orm.Entity()
export class BbsArticle {
    @orm.PrimaryGeneratedColumn("uuid")
    public readonly id!: string;

    @safe.Belongs.ManyToOne(
        () => BbsGroup, // parent entity
        "uuid", // parent entity's PK type
        "bbs_group_id", // foreign key field name
        { index: true }, // options
    )
    public readonly group!: safe.Belongs.ManyToOne<BbsGroup, "uuid">;

    @safe.Belongs.ManyToOne(
        () => BbsArticle, // parent entity
        (parent) => parent.children, // accessor from parent
        "uuid", // parent entity's PK type
        "parent_id", // foreign key field name
        { index: true, nullable: true }, // options
    )
    public readonly parent!: safe.Belongs.ManyToOne<BbsArticle, "uuid", { nullable: true }>;

    @safe.Has.ManyToOne(
        () => BbsArticle, // child entity
        (child) => child.parent, // accessor from child
        (x, y) => x.created_at.getTime() - y.created_at.getTime(),
            // comparator for sorting
    )
    public readonly children!: safe.Has.OneToMany<BbsArticle>;
}
```




## Belongs.OneToOne
```typescript
import * as orm from "typeorm";
import safe from "safe-typeorm";

@orm.Entity()
export class BbsQuestion {
    @safe.Belongs.OneToOne(
        () => BbsArticle, // parent entity
        "uuid", // parent entity's PK type
        "id", // foreign key field name
        { primary: true }, // it can be PK by itself
    )
    public readonly base!: safe.Belongs.OneToOne<BbsArticle, "uuid">;

    @orm.Column("bool")
    public readonly secret!: boolean;
    
    @safe.Has.OneToOne(
        () => BbsQuestionAnswer,
        (answer) => answer.question,
    )
    public readonly answer!: safe.Has.OneToOne<BbsQuestionAnswer>;
}
```

```typescript
import * as orm from "typeorm";
import safe from "safe-typeorm";

export class BbsQuestionAnswer {
    @safe.Belongs.OneToOne(
        () => BbsArticle, // parent entity
        "uuid", // parent entity's PK type
        "id", // foreign key field name
        { primary: true }, // it can be PK by itself
    )
    public readonly base!: safe.Belongs.OneToOne<BbsArticle, "uuid">;

    @safe.Belongs.OneToOne(
        () => BbsQuestion, // parent entity
        (question) => question.answer, // accessor from parent
        "uuid", // parent entity's PK type
        "question_id", // foreign key field name
        // no option, then becomes UK
    )
    public readonly question!: safe.Belongs.OneToOne<BbsQuestion, "uuid">;
}
```




## Has.OneToOne
```typescript
export class BbsArticle {
    public readonly question!: safe.Has.OneToOne<BbsQuestionArticle>;
}

export class BbsQuestion {
    public readonly answer!: safe.Has.OneToOne<BbsQuestionAnswer>;
}
```




## Has.OneToMany
```typescript
import * as orm from "typeorm";
import safe from "safe-typeorm";

export class BbsArticle {
    @safe.Has.OneToMany(
        () => BbsArticleComment, 
        (comment) => comment.article
    )
    public readonly comments!: safe.Has.OneToMany<BbsArticleComment>;

    @safe.Has.OneToMany(
        () => BbsArticleContent, // child entity 
        (content) => content.article, // accessor from child
        (x, y) => x.created_at.getTime() - y.created_at.getTime(),
            // comparator for sorting
    )
    public readonly contents!: safe.Has.OneToMany<BbsArticleContent>;
}
```




## Has.ManyToMany
```typescript
export class BbsArticleContent {
    @safe.Has.ManyToMany(
        () => AttachmentFile, // target entity
        () => BbsArticleContentFile, // router entity
        (pair) => pair.content, // accessor from router to currnet
        (pair) => pair.file, // accessor from router to target
    )
    public readonly files!: safe.Has.ManyToMany<AttachmentFile, BbsArticleContentFile>;
}
```




## External
